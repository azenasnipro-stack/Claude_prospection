---
description: Générer un visuel publicitaire via OpenRouter. Enrichit le prompt avec le brief créatif et sauvegardé dans Airtable + localement.
---
# Visuel Generate - Generateur de visuels publicitaires

Généré un visuel publicitaire professionnel via OpenRouter (Gemini).

## Quand activer

- L'utilisateur tape `/visuel`
- L'utilisateur demande de générer/créer un visuel ou une image

## Prérequis

```
1. Lire memory/identity/brand.md -> couleurs, style, ton, elements visuels
   Si vide ou "[A CONFIGURER]" -> "Lance /brief d'abord pour définir ton identité visuelle."

2. Lire memory/operational/config.md -> Base ID Airtable, Table Visuels ID

3. Vérifier OPENROUTER_API_KEY : echo $OPENROUTER_API_KEY
   Si vide -> "Configure ta clé API : export OPENROUTER_API_KEY='ta-clé' (https://openrouter.ai/keys)"
```

## Workflow

### Étape 1 : Choix du prompt

```
"Quel visuel tu veux générer ?

Option A : Décris ce que tu veux en quelques mots
           Exemple : 'une personne travaillant sur son laptop dans un cafe lumineux'

Option B : Laisse-moi te proposer des idées basées sur ton brief créatif

Option C : Généré un visuel pour une campagne existante
           (je m'inspiré de l'offre et de l'ICP)"
```

Si Option B, générer 3-4 suggestions basées sur `brand.md` + `offer.md` + `icp.md` :
```
"Voici quelques idées pour [marque] :

1. [Suggestion lifestyle basée sur le public cible]
2. [Suggestion produit/service basée sur l'offre]
3. [Suggestion branding basée sur les couleurs et le ton]
4. [Suggestion emotion basée sur le problème de l'ICP]

Choisis un numéro ou donne-moi ta propre idée."
```

### Étape 2 : Choix du modèle et format

```
"Quel modèle ?
a) Gemini Flash (gratuit) - Rapide, bon pour la plupart des visuels (recommandé)
b) Gemini Pro - Qualite max, compositions complexes

Quel format ?
a) Carre 1080x1080 - Feed Facebook/Instagram (recommandé)
b) Paysage 1200x628 - Facebook link ads / Google Display
c) Story 1080x1920 - Stories/Reels Instagram"
```

Par defaut : Gemini Flash + square.

### Étape 3 : Enrichissement du prompt

TOUJOURS enrichir le prompt utilisateur avec le brief créatif (brand.md).

```
Prompt enrichi = prompt utilisateur + enrichissement automatique

Enrichissement a ajouter :
- Style : "{style} photography/illustration"
- Ton : "{ton} aesthetic"
- Couleurs : "featuring {couleurs} color palette"
- Qualite : "professional commercial quality, suitable for social media advertising"
- Format : "aspect ratio [format] at [dimensions]"
- Elements obligatoires depuis brand.md
- Negative prompt implicite : exclure les elements "à éviter" du brief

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

Modèle : [nom] | Format : [format]
On généré ? (oui / modifier)"
```

### Étape 4 : Génération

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
       "messages": [{"rôle": "user", "content": "[prompt enrichi]"}],
       "modalities": ["image", "text"],
       "response_format": {"type": "image"}
     }'

3. Extraire l'image base64 de la réponse

4. Sauvegarder localement :
   - Dossier : generated/{campagne}/{format}/
   - Nom : {modèle}_{format}_{timestamp}.png
   - Decoder le base64 : echo "[base64]" | base64 -d > "chemin/fichier.png"

5. Sauvegarder dans Airtable (table Visuels) :
   mcp__airtable__create_record(
     baseId, tableId,
     fields: {
       "Nom": "{modèle}_{format}_{date}",
       "Type": "Image",
       "Prompt": prompt_enrichi,
       "Format": format_utilise,
       "Statut": "Généré",
       "Date création": date_jour
     }
   )

   Puis uploader le fichier :
   mcp__airtable__upload_attachment(baseId, tableId, recordId, fieldName="Fichier", filePath="chemin/fichier.png")
```

### Étape 5 : Apercu et décision

```
"Voici ton visuel :

[Afficher l'image via Read]

Modèle : [modèle] | Format : [format]
Fichier : generated/[campagne]/[format]/[nom].png

Qu'est-ce que tu veux faire ?
a) Valider (statut -> Valide)
b) Rejeter et régénérer (même prompt, nouveau résultat)
c) Modifier le prompt et régénérer
d) Générer des variations (/visuel-batch)
e) Utiliser dans une campagne (/meta-campaign ou /google-campaign)"
```

### Étape 6 : Modèles OpenRouter référence

| Modèle | Model ID | Usage |
|--------|----------|-------|
| Gemini Flash | `google/gemini-2.0-flash-exp:free` | Rapide, gratuit, polyvalent |
| Gemini Pro | `google/gemini-2.5-pro-preview-03-25` | Qualite max, compositions complexes |

## Règles

- TOUJOURS enrichir le prompt avec le brief créatif (brand.md)
- TOUJOURS inclure le format/dimensions souhaites dans le prompt (pas de parametre image_size avec OpenRouter)
- TOUJOURS sauvegarder localement dans generated/ ET dans Airtable
- TOUJOURS montrer l'apercu apres génération
- Nommer les fichiers : `{modèle}_{format}_{timestamp}.png`
- Utiliser les valeurs EXACTES des singleSelect d'Airtable
- NE PAS générer sans confirmation de l'utilisateur
