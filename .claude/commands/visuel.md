---
description: Generer un visuel publicitaire via OpenRouter. Enrichit le prompt avec le brief creatif et sauvegarde dans Airtable + localement.
---
# Visuel Generate - Generateur de visuels publicitaires

Genere un visuel publicitaire professionnel via OpenRouter (Gemini).

## Quand activer

- L'utilisateur tape `/visuel`
- L'utilisateur demande de generer/creer un visuel ou une image

## Pre-requis

```
1. Lire memory/identity/brand.md -> couleurs, style, ton, elements visuels
   Si vide ou "[A CONFIGURER]" -> "Lance /brief d'abord pour definir ton identite visuelle."

2. Lire memory/operational/config.md -> Base ID Airtable, Table Visuels ID

3. Verifier OPENROUTER_API_KEY : echo $OPENROUTER_API_KEY
   Si vide -> "Configure ta cle API : export OPENROUTER_API_KEY='ta-cle' (https://openrouter.ai/keys)"
```

## Workflow

### Etape 1 : Choix du prompt

```
"Quel visuel tu veux generer ?

Option A : Decris ce que tu veux en quelques mots
           Exemple : 'une personne travaillant sur son laptop dans un cafe lumineux'

Option B : Laisse-moi te proposer des idees basees sur ton brief creatif

Option C : Genere un visuel pour une campagne existante
           (je m'inspire de l'offre et de l'ICP)"
```

Si Option B, generer 3-4 suggestions basees sur `brand.md` + `offer.md` + `icp.md` :
```
"Voici quelques idees pour [marque] :

1. [Suggestion lifestyle basee sur le public cible]
2. [Suggestion produit/service basee sur l'offre]
3. [Suggestion branding basee sur les couleurs et le ton]
4. [Suggestion emotion basee sur le probleme de l'ICP]

Choisis un numero ou donne-moi ta propre idee."
```

### Etape 2 : Choix du modele et format

```
"Quel modele ?
a) Gemini Flash (gratuit) - Rapide, bon pour la plupart des visuels (recommande)
b) Gemini Pro - Qualite max, compositions complexes

Quel format ?
a) Carre 1080x1080 - Feed Facebook/Instagram (recommande)
b) Paysage 1200x628 - Facebook link ads / Google Display
c) Story 1080x1920 - Stories/Reels Instagram"
```

Par defaut : Gemini Flash + square.

### Etape 3 : Enrichissement du prompt

TOUJOURS enrichir le prompt utilisateur avec le brief creatif (brand.md).

```
Prompt enrichi = prompt utilisateur + enrichissement automatique

Enrichissement a ajouter :
- Style : "{style} photography/illustration"
- Ton : "{ton} aesthetic"
- Couleurs : "featuring {couleurs} color palette"
- Qualite : "professional commercial quality, suitable for social media advertising"
- Format : "aspect ratio [format] at [dimensions]"
- Elements obligatoires depuis brand.md
- Negative prompt implicite : exclure les elements "a eviter" du brief

Exemple :
- User : "une femme entrepreneur dans un bureau moderne"
- Brief : ton=professionnel, style=minimaliste, couleurs=bleu et blanc
- Format : square 1080x1080
- Enrichi : "a woman entrepreneur in a modern office, minimalist professional photography,
  blue and white color accents, clean composition, natural lighting, commercial quality,
  square format 1080x1080, suitable for social media advertising"
```

Montrer le prompt enrichi :
```
"Voici le prompt que je vais envoyer :

---
[prompt enrichi]
---

Modele : [nom] | Format : [format]
On genere ? (oui / modifier)"
```

### Etape 4 : Generation

```
1. Determiner la campagne :
   - Si specifiee par l'utilisateur : utiliser celle-la
   - Sinon : "Sans campagne" ou demander

2. Appeler OpenRouter :
   curl -X POST "https://openrouter.ai/api/v1/chat/completions" \
     -H "Authorization: Bearer $OPENROUTER_API_KEY" \
     -H "Content-Type: application/json" \
     -d '{
       "model": "google/gemini-2.0-flash-exp:free",
       "messages": [{"role": "user", "content": "[prompt enrichi]"}],
       "modalities": ["image", "text"],
       "response_format": {"type": "image"}
     }'

3. Extraire l'image base64 de la reponse

4. Sauvegarder localement :
   - Dossier : generated/{campagne}/{format}/
   - Nom : {modele}_{format}_{timestamp}.png
   - Decoder le base64 : echo "[base64]" | base64 -d > "chemin/fichier.png"

5. Sauvegarder dans Airtable (table Visuels) :
   mcp__airtable__create_record(
     baseId, tableId,
     fields: {
       "Nom": "{modele}_{format}_{date}",
       "Type": "Image",
       "Prompt": prompt_enrichi,
       "Format": format_utilise,
       "Statut": "Genere",
       "Date creation": date_jour
     }
   )

   Puis uploader le fichier :
   mcp__airtable__upload_attachment(baseId, tableId, recordId, fieldName="Fichier", filePath="chemin/fichier.png")
```

### Etape 5 : Apercu et decision

```
"Voici ton visuel :

[Afficher l'image via Read]

Modele : [modele] | Format : [format]
Fichier : generated/[campagne]/[format]/[nom].png

Qu'est-ce que tu veux faire ?
a) Valider (statut -> Valide)
b) Rejeter et regenerer (meme prompt, nouveau resultat)
c) Modifier le prompt et regenerer
d) Generer des variations (/visuel-batch)
e) Utiliser dans une campagne (/meta-campaign ou /google-campaign)"
```

### Etape 6 : Modeles OpenRouter reference

| Modele | Model ID | Usage |
|--------|----------|-------|
| Gemini Flash | `google/gemini-2.0-flash-exp:free` | Rapide, gratuit, polyvalent |
| Gemini Pro | `google/gemini-2.5-pro-preview-03-25` | Qualite max, compositions complexes |

## Regles

- TOUJOURS enrichir le prompt avec le brief creatif (brand.md)
- TOUJOURS inclure le format/dimensions souhaites dans le prompt (pas de parametre image_size avec OpenRouter)
- TOUJOURS sauvegarder localement dans generated/ ET dans Airtable
- TOUJOURS montrer l'apercu apres generation
- Nommer les fichiers : `{modele}_{format}_{timestamp}.png`
- Utiliser les valeurs EXACTES des singleSelect d'Airtable
- NE PAS generer sans confirmation de l'utilisateur
