---
name: visuel-batch
description: Generer des visuels publicitaires en lot via fal.ai. Combinaisons modeles x formats x variations avec estimation de cout.
trigger_keywords:
  - visuel batch
  - generer visuels
  - visuels en lot
  - batch visuels
  - generer variations
  - lot images
related_skills:
  - visuel
  - gallery
  - brief
  - meta-creative-test
  - meta-campaign
---

# Visuel Batch - Generation de visuels en lot

Genere plusieurs visuels publicitaires en une seule commande via fal.ai.

## Quand activer

- L'utilisateur tape `/visuel-batch`
- L'utilisateur veut generer plusieurs visuels d'un coup

## Pre-requis

```
1. Lire memory/identity/brand.md -> couleurs, style, ton, elements visuels
   Si vide ou "[A CONFIGURER]" -> "Lance /brief d'abord pour definir ton identite visuelle."

2. Lire memory/operational/config.md -> Base ID Airtable, Table Visuels ID

3. Verifier FAL_API_KEY : echo $FAL_API_KEY
   Si vide -> "Configure ta cle API : export FAL_API_KEY='ta-cle'"
```

## Workflow

### Etape 1 : Prompt de base

```
"On va generer plusieurs visuels d'un coup.

D'abord, donne-moi le prompt de base :

Option A : Decris ce que tu veux en quelques mots
           Exemple : 'une personne travaillant sur son laptop dans un cafe lumineux'

Option B : Laisse-moi te proposer des idees basees sur ton brief creatif

Option C : Utilise un prompt d'une campagne existante"
```

Si Option B, generer 3-4 suggestions basees sur `brand.md` + `offer.md` + `icp.md`.

### Etape 2 : Matrice de generation

```
"Super ! Maintenant, definis la matrice de generation :

MODELES (choisis 1 ou plusieurs) :
a) Flux 2 Pro ($0.055) - Photorealiste, polyvalent (recommande)
b) Recraft V4 ($0.04) - Design pro, coherence marque
c) Ideogram V3 ($0.05) - Texte lisible dans l'image
d) Nano Banana Pro ($0.15) - Qualite max
e) Nano Banana 2 ($0.08) - Rapide, vibrant

FORMATS (choisis 1 ou plusieurs) :
a) Carre 1080x1080 - Feed Facebook/Instagram
b) Paysage 1200x628 - Facebook link ads / Google Display
c) Story 1080x1920 - Stories/Reels Instagram

VARIATIONS :
Combien de variations par combinaison ? (1 a 5, defaut : 3)

Exemple : 2 modeles x 2 formats x 3 variations = 12 visuels"
```

Par defaut : Flux 2 Pro + square + 3 variations.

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
```

Pour les variations, ajouter des modificateurs :
```
Variation 1 : prompt enrichi + "bright natural lighting, front angle"
Variation 2 : prompt enrichi + "dramatic side lighting, close-up"
Variation 3 : prompt enrichi + "soft ambient lighting, wide shot"
```

### Etape 4 : Estimation du cout

```
"=== ESTIMATION DU COUT ===

Matrice : [X] modele(s) x [X] format(s) x [X] variation(s) = [TOTAL] visuels

| Modele | Prix unitaire | Nombre | Sous-total |
|--------|--------------|--------|------------|
| [modele 1] | $[X] | [X] | $[X] |
| [modele 2] | $[X] | [X] | $[X] |

COUT TOTAL : $[X]

On genere ? (oui / modifier la matrice)"
```

REGLE : Si plus de 10 visuels, TOUJOURS demander confirmation explicite.

### Etape 5 : Generation

```
1. Determiner la campagne :
   - Si specifiee par l'utilisateur : utiliser celle-la
   - Sinon : "Sans campagne" ou demander

2. Pour chaque combinaison (modele x format x variation) :
   a. Enrichir le prompt avec le modificateur de variation
   b. Appeler fal.ai :
      curl -X POST "https://fal.run/{endpoint}" \
        -H "Authorization: Key $FAL_API_KEY" \
        -H "Content-Type: application/json" \
        -d '{"prompt": "[prompt enrichi + variation]", "image_size": {"width": W, "height": H}, "num_images": 1}'
   c. Recuperer l'URL de l'image
   d. Telecharger localement dans generated/{campagne}/{format}/
   e. Nommer : {modele}_{format}_{variation}_{timestamp}.png

3. Paralleliser : max 4 appels simultanes

4. Afficher la progression :
   "Generation en cours... [X]/[TOTAL]
   - [modele] [format] var[N] : OK
   - [modele] [format] var[N] : En cours..."
```

### Etape 6 : Sauvegarde Airtable

```
Pour chaque visuel genere :
mcp__airtable__create_record(
  baseId, tableId,
  fields: {
    "Nom": "{modele}_{format}_{variation}_{date}",
    "Campagne": nom_campagne,
    "Prompt": prompt_enrichi_variation,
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

### Etape 7 : Resume et apercu

```
"=== GENERATION TERMINEE ===

[TOTAL] visuels generes en [X] secondes

| # | Modele | Format | Variation | Fichier |
|---|--------|--------|-----------|---------|
| 1 | [mod] | [fmt] | Var 1 | generated/[camp]/[fmt]/[nom].png |
| 2 | [mod] | [fmt] | Var 2 | generated/[camp]/[fmt]/[nom].png |
| ... |

Cout total : $[X]

Tu veux :
a) Voir les visuels un par un (/gallery)
b) Valider les meilleurs et rejeter les autres
c) Generer plus de variations sur un visuel specifique
d) Utiliser ces visuels dans un test A/B (/meta-creative-test)
e) Lancer une campagne avec ces visuels (/meta-campaign)"
```

### Etape 8 : Modeles fal.ai reference

| Modele | Endpoint | Prix | Usage |
|--------|----------|------|-------|
| Flux 2 Pro | `fal-ai/flux-pro/v1.1` | $0.055 | Photorealiste, polyvalent |
| Recraft V4 | `fal-ai/recraft-v3` | $0.04 | Design pro, coherence marque |
| Ideogram V3 | `fal-ai/ideogram/v2` | $0.05 | Texte lisible dans l'image |
| Nano Banana Pro | `fal-ai/nano-banana-pro` | $0.15 | Qualite max |
| Nano Banana 2 | `fal-ai/nano-banana-2` | $0.08 | Rapide, vibrant |

## Regles

- TOUJOURS enrichir CHAQUE prompt avec le brief creatif (brand.md)
- TOUJOURS afficher le cout total AVANT de generer
- TOUJOURS demander confirmation si plus de 10 visuels
- TOUJOURS sauvegarder localement dans generated/ ET dans Airtable
- Maximum 4 appels fal.ai simultanes
- Maximum 20 visuels par batch (au-dela, decouper en plusieurs batches)
- Nommer les fichiers : `{modele}_{format}_{variation}_{timestamp}.png`
- Utiliser les valeurs EXACTES des singleSelect d'Airtable
- NE PAS generer sans confirmation de l'utilisateur
- Varier les modificateurs de prompt entre les variations (eclairage, angle, ambiance)
