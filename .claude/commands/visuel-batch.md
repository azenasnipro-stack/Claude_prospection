---
description: Generer des visuels publicitaires en lot via OpenRouter. Combinaisons modeles x formats x variations avec estimation de cout.
---
# Visuel Batch - Generation de visuels en lot

Genere plusieurs visuels publicitaires en une seule commande via OpenRouter.

## Quand activer

- L'utilisateur tape `/visuel-batch`
- L'utilisateur veut generer plusieurs visuels d'un coup

## Pre-requis

```
1. Lire memory/identity/brand.md -> couleurs, style, ton, elements visuels
   Si vide ou "[A CONFIGURER]" -> "Lance /brief d'abord pour definir ton identite visuelle."

2. Lire memory/operational/config.md -> Base ID Airtable, Table Visuels ID

3. Verifier OPENROUTER_API_KEY : echo $OPENROUTER_API_KEY
   Si vide -> "Configure ta cle API : export OPENROUTER_API_KEY='ta-cle' (https://openrouter.ai/keys)"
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
a) Gemini Flash (gratuit) - Rapide, polyvalent (recommande)
b) Gemini Pro - Qualite max, compositions complexes

FORMATS (choisis 1 ou plusieurs) :
a) Carre 1080x1080 - Feed Facebook/Instagram
b) Paysage 1200x628 - Facebook link ads / Google Display
c) Story 1080x1920 - Stories/Reels Instagram

VARIATIONS :
Combien de variations par combinaison ? (1 a 5, defaut : 3)

Exemple : 1 modele x 2 formats x 3 variations = 6 visuels"
```

Par defaut : Gemini Flash + square + 3 variations.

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
```

Pour les variations, ajouter des modificateurs :
```
Variation 1 : prompt enrichi + "bright natural lighting, front angle"
Variation 2 : prompt enrichi + "dramatic side lighting, close-up"
Variation 3 : prompt enrichi + "soft ambient lighting, wide shot"
```

### Etape 4 : Confirmation

```
"=== MATRICE DE GENERATION ===

[X] modele(s) x [X] format(s) x [X] variation(s) = [TOTAL] visuels

Modele : Gemini Flash (gratuit) / Gemini Pro

On genere ? (oui / modifier la matrice)"
```

REGLE : Si plus de 10 visuels, TOUJOURS demander confirmation explicite.

### Etape 5 : Generation

```
1. Determiner la campagne :
   - Si specifiee par l'utilisateur : utiliser celle-la
   - Sinon : "Sans campagne" ou demander

2. Pour chaque combinaison (modele x format x variation) :
   a. Enrichir le prompt avec le modificateur de variation + format/dimensions
   b. Appeler OpenRouter :
      curl -X POST "https://openrouter.ai/api/v1/chat/completions" \
        -H "Authorization: Bearer $OPENROUTER_API_KEY" \
        -H "Content-Type: application/json" \
        -d '{
          "model": "google/gemini-2.0-flash-exp:free",
          "messages": [{"role": "user", "content": "[prompt enrichi + variation + format]"}],
          "modalities": ["image", "text"],
          "response_format": {"type": "image"}
        }'
   c. Extraire l'image base64 de la reponse
   d. Decoder et sauvegarder localement dans generated/{campagne}/{format}/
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
    "Type": "Image",
    "Prompt": prompt_enrichi_variation,
    "Format": format_utilise,
    "Statut": "Genere",
    "Date creation": date_jour
  }
)

Puis uploader le fichier :
mcp__airtable__upload_attachment(baseId, tableId, recordId, fieldName="Fichier", filePath="chemin/fichier.png")
```

### Etape 7 : Resume et apercu

```
"=== GENERATION TERMINEE ===

[TOTAL] visuels generes

| # | Modele | Format | Variation | Fichier |
|---|--------|--------|-----------|---------|
| 1 | [mod] | [fmt] | Var 1 | generated/[camp]/[fmt]/[nom].png |
| 2 | [mod] | [fmt] | Var 2 | generated/[camp]/[fmt]/[nom].png |
| ... |

Tu veux :
a) Voir les visuels un par un (/gallery)
b) Valider les meilleurs et rejeter les autres
c) Generer plus de variations sur un visuel specifique
d) Utiliser ces visuels dans un test A/B (/meta-creative-test)
e) Lancer une campagne avec ces visuels (/meta-campaign)"
```

### Etape 8 : Modeles OpenRouter reference

| Modele | Model ID | Usage |
|--------|----------|-------|
| Gemini Flash | `google/gemini-2.0-flash-exp:free` | Rapide, gratuit, polyvalent |
| Gemini Pro | `google/gemini-2.5-pro-preview-03-25` | Qualite max, compositions complexes |

## Regles

- TOUJOURS enrichir CHAQUE prompt avec le brief creatif (brand.md)
- TOUJOURS inclure le format/dimensions dans le prompt (pas de parametre image_size avec OpenRouter)
- TOUJOURS demander confirmation si plus de 10 visuels
- TOUJOURS sauvegarder localement dans generated/ ET dans Airtable
- Maximum 4 appels OpenRouter simultanes
- Maximum 20 visuels par batch (au-dela, decouper en plusieurs batches)
- Nommer les fichiers : `{modele}_{format}_{variation}_{timestamp}.png`
- Utiliser les valeurs EXACTES des singleSelect d'Airtable
- NE PAS generer sans confirmation de l'utilisateur
- Varier les modificateurs de prompt entre les variations (eclairage, angle, ambiance)
