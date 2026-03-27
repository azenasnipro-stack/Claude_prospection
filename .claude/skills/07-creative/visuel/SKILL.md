---
name: visuel
description: Generer un visuel publicitaire via fal.ai. Choisit le modele, le format, enrichit le prompt avec le brief creatif, et sauvegarde dans Airtable + localement.
trigger_keywords:
  - visuel
  - generer visuel
  - creer image
  - nouveau visuel
  - generer pub
  - image publicitaire
  - creer visuel
related_skills:
  - visuel-batch
  - gallery
  - brief
  - meta-campaign
  - google-campaign
---

# Visuel Generate - Generateur de visuels publicitaires

Genere un visuel publicitaire professionnel via fal.ai.

## Quand activer

- L'utilisateur tape `/visuel`
- L'utilisateur demande de generer/creer un visuel ou une image

## Pre-requis

```
1. Lire memory/identity/brand.md -> couleurs, style, ton, elements visuels
   Si vide ou "[A CONFIGURER]" -> "Lance /brief d'abord pour definir ton identite visuelle."

2. Lire memory/operational/config.md -> Base ID Airtable, Table Visuels ID

3. Verifier FAL_API_KEY : echo $FAL_API_KEY
   Si vide -> "Configure ta cle API : export FAL_API_KEY='ta-cle'"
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
a) Flux 2 Pro ($0.055) - Photorealiste, le plus polyvalent (recommande)
b) Recraft V4 ($0.04) - Design pro, illustrations, coherence marque
c) Ideogram V3 ($0.05) - Ideal si tu veux du texte lisible dans l'image
d) Nano Banana Pro ($0.15) - Qualite max, compositions complexes
e) Nano Banana 2 ($0.08) - Rapide, vibrant, bon rapport qualite/prix

Quel format ?
a) Carre 1080x1080 - Feed Facebook/Instagram (recommande)
b) Paysage 1200x628 - Facebook link ads / Google Display
c) Story 1080x1920 - Stories/Reels Instagram"
```

Par defaut : Flux 2 Pro + square.

### Etape 3 : Enrichissement du prompt

TOUJOURS enrichir le prompt utilisateur avec le brief creatif (brand.md).

```
Prompt enrichi = prompt utilisateur + enrichissement automatique

Enrichissement a ajouter :
- Style : "{style} photography/illustration"
- Ton : "{ton} aesthetic"
- Couleurs : "featuring {couleurs} color palette"
- Qualite : "professional commercial quality, suitable for social media advertising"
- Elements obligatoires depuis brand.md
- Negative prompt implicite : exclure les elements "a eviter" du brief

Exemple :
- User : "une femme entrepreneur dans un bureau moderne"
- Brief : ton=professionnel, style=minimaliste, couleurs=bleu et blanc
- Enrichi : "a woman entrepreneur in a modern office, minimalist professional photography,
  blue and white color accents, clean composition, natural lighting, commercial quality,
  suitable for social media advertising"
```

Montrer le prompt enrichi :
```
"Voici le prompt que je vais envoyer :

---
[prompt enrichi]
---

Modele : [nom] | Format : [format] | Cout : $[prix]
On genere ? (oui / modifier)"
```

### Etape 4 : Generation

```
1. Determiner la campagne :
   - Si specifiee par l'utilisateur : utiliser celle-la
   - Sinon : "Sans campagne" ou demander

2. Appeler fal.ai :
   curl -X POST "https://fal.run/{endpoint}" \
     -H "Authorization: Key $FAL_API_KEY" \
     -H "Content-Type: application/json" \
     -d '{"prompt": "[prompt enrichi]", "image_size": {"width": W, "height": H}, "num_images": 1}'

3. Recuperer l'URL de l'image (images[0].url)

4. Telecharger localement :
   - Dossier : generated/{campagne}/{format}/
   - Nom : {modele}_{format}_{timestamp}.png
   - Commande : curl -o "chemin/fichier.png" "URL_image"

5. Sauvegarder dans Airtable (table Visuels) :
   mcp__airtable__create_record(
     baseId, tableId,
     fields: {
       "Nom": "{modele}_{format}_{date}",
       "Campagne": nom_campagne,
       "Prompt": prompt_enrichi,
       "Modele": modele_utilise,
       "Format": format_utilise,
       "Dimensions": "WxH",
       "Statut": "Genere",
       "Cout": prix_modele,
       "Date creation": date_jour
     }
   )

   Puis uploader l'image :
   mcp__airtable__upload_attachment(baseId, tableId, recordId, fieldName="Image", url=url_fal)
```

### Etape 5 : Apercu et decision

```
"Voici ton visuel :

[Afficher l'image via Read]

Modele : [modele] | Format : [format] | Cout : $[cout]
Fichier : generated/[campagne]/[format]/[nom].png

Qu'est-ce que tu veux faire ?
a) Valider (statut -> Valide)
b) Rejeter et regenerer (meme prompt, nouveau resultat)
c) Modifier le prompt et regenerer
d) Generer des variations (/visuel-batch)
e) Utiliser dans une campagne (/meta-campaign ou /google-campaign)"
```

### Etape 6 : Modeles fal.ai reference

| Modele | Endpoint | Prix | Usage |
|--------|----------|------|-------|
| Flux 2 Pro | `fal-ai/flux-pro/v1.1` | $0.055 | Photorealiste, polyvalent |
| Recraft V4 | `fal-ai/recraft-v3` | $0.04 | Design pro, coherence marque |
| Ideogram V3 | `fal-ai/ideogram/v2` | $0.05 | Texte lisible dans l'image |
| Nano Banana Pro | `fal-ai/nano-banana-pro` | $0.15 | Qualite max |
| Nano Banana 2 | `fal-ai/nano-banana-2` | $0.08 | Rapide, vibrant |

## Regles

- TOUJOURS enrichir le prompt avec le brief creatif (brand.md)
- TOUJOURS afficher le cout AVANT de generer
- TOUJOURS sauvegarder localement dans generated/ ET dans Airtable
- TOUJOURS montrer l'apercu apres generation
- Nommer les fichiers : `{modele}_{format}_{timestamp}.png`
- Utiliser les valeurs EXACTES des singleSelect d'Airtable
- NE PAS generer sans confirmation de l'utilisateur
