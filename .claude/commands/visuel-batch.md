---
description: Générer des visuels publicitaires en lot via OpenRouter. Combinaisons modèles x formats x variations avec estimation de coût.
---
# Visuel Batch - Génération de visuels en lot

Généré plusieurs visuels publicitaires en une seule commande via OpenRouter.

## Quand activer

- L'utilisateur tape `/visuel-batch`
- L'utilisateur veut générer plusieurs visuels d'un coup

## Prérequis

```
1. Lire memory/identity/brand.md -> couleurs, style, ton, elements visuels
   Si vide ou "[A CONFIGURER]" -> "Lance /brief d'abord pour définir ton identité visuelle."

2. Lire memory/operational/config.md -> Base ID Airtable, Table Visuels ID

3. Vérifier OPENROUTER_API_KEY : echo $OPENROUTER_API_KEY
   Si vide -> "Configure ta clé API : export OPENROUTER_API_KEY='ta-clé' (https://openrouter.ai/keys)"
```

## Workflow

### Étape 1 : Prompt de base

```
"On va générer plusieurs visuels d'un coup.

D'abord, donne-moi le prompt de base :

Option A : Décris ce que tu veux en quelques mots
           Exemple : 'une personne travaillant sur son laptop dans un cafe lumineux'

Option B : Laisse-moi te proposer des idées basées sur ton brief créatif

Option C : Utilise un prompt d'une campagne existante"
```

Si Option B, générer 3-4 suggestions basées sur `brand.md` + `offer.md` + `icp.md`.

### Étape 2 : Matrice de génération

```
"Super ! Maintenant, définis la matrice de génération :

MODELES (choisis 1 ou plusieurs) :
a) Gemini Flash (gratuit) - Rapide, polyvalent (recommandé)
b) Gemini Pro - Qualite max, compositions complexes

FORMATS (choisis 1 ou plusieurs) :
a) Carre 1080x1080 - Feed Facebook/Instagram
b) Paysage 1200x628 - Facebook link ads / Google Display
c) Story 1080x1920 - Stories/Reels Instagram

VARIATIONS :
Combien de variations par combinaison ? (1 a 5, defaut : 3)

Exemple : 1 modèle x 2 formats x 3 variations = 6 visuels"
```

Par defaut : Gemini Flash + square + 3 variations.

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
```

Pour les variations, ajouter des modificateurs :
```
Variation 1 : prompt enrichi + "bright natural lighting, front angle"
Variation 2 : prompt enrichi + "dramatic side lighting, close-up"
Variation 3 : prompt enrichi + "soft ambient lighting, wide shot"
```

### Étape 4 : Confirmation

```
"=== MATRICE DE GENERATION ===

[X] modèle(s) x [X] format(s) x [X] variation(s) = [TOTAL] visuels

Modèle : Gemini Flash (gratuit) / Gemini Pro

On généré ? (oui / modifier la matrice)"
```

REGLE : Si plus de 10 visuels, TOUJOURS demander confirmation explicite.

### Étape 5 : Génération

```
1. Determiner la campagne :
   - Si specifiee par l'utilisateur : utiliser celle-la
   - Sinon : "Sans campagne" ou demander

2. Pour chaque combinaison (modèle x format x variation) :
   a. Enrichir le prompt avec le modificateur de variation + format/dimensions
   b. Appeler OpenRouter :
      curl -X POST "https://openrouter.ai/api/v1/chat/completions" \
        -H "Authorization: Bearer $OPENROUTER_API_KEY" \
        -H "Content-Type: application/json" \
        -d '{
          "model": "google/gemini-2.0-flash-exp:free",
          "messages": [{"rôle": "user", "content": "[prompt enrichi + variation + format]"}],
          "modalities": ["image", "text"],
          "response_format": {"type": "image"}
        }'
   c. Extraire l'image base64 de la réponse
   d. Decoder et sauvegarder localement dans generated/{campagne}/{format}/
   e. Nommer : {modèle}_{format}_{variation}_{timestamp}.png

3. Paralleliser : max 4 appels simultanes

4. Afficher la progression :
   "Génération en cours... [X]/[TOTAL]
   - [modèle] [format] var[N] : OK
   - [modèle] [format] var[N] : En cours..."
```

### Étape 6 : Sauvegardé Airtable

```
Pour chaque visuel généré :
mcp__airtable__create_record(
  baseId, tableId,
  fields: {
    "Nom": "{modèle}_{format}_{variation}_{date}",
    "Type": "Image",
    "Prompt": prompt_enrichi_variation,
    "Format": format_utilise,
    "Statut": "Généré",
    "Date création": date_jour
  }
)

Puis uploader le fichier :
mcp__airtable__upload_attachment(baseId, tableId, recordId, fieldName="Fichier", filePath="chemin/fichier.png")
```

### Étape 7 : Résumé et apercu

```
"=== GENERATION TERMINEE ===

[TOTAL] visuels générés

| # | Modèle | Format | Variation | Fichier |
|---|--------|--------|-----------|---------|
| 1 | [mod] | [fmt] | Var 1 | generated/[camp]/[fmt]/[nom].png |
| 2 | [mod] | [fmt] | Var 2 | generated/[camp]/[fmt]/[nom].png |
| ... |

Tu veux :
a) Voir les visuels un par un (/gallery)
b) Valider les meilleurs et rejeter les autres
c) Générer plus de variations sur un visuel spécifique
d) Utiliser ces visuels dans un test A/B (/meta-creative-test)
e) Lancer une campagne avec ces visuels (/meta-campaign)"
```

### Étape 8 : Modèles OpenRouter référence

| Modèle | Model ID | Usage |
|--------|----------|-------|
| Gemini Flash | `google/gemini-2.0-flash-exp:free` | Rapide, gratuit, polyvalent |
| Gemini Pro | `google/gemini-2.5-pro-preview-03-25` | Qualite max, compositions complexes |

## Règles

- TOUJOURS enrichir CHAQUE prompt avec le brief créatif (brand.md)
- TOUJOURS inclure le format/dimensions dans le prompt (pas de parametre image_size avec OpenRouter)
- TOUJOURS demander confirmation si plus de 10 visuels
- TOUJOURS sauvegarder localement dans generated/ ET dans Airtable
- Maximum 4 appels OpenRouter simultanes
- Maximum 20 visuels par batch (au-dela, découper en plusieurs batches)
- Nommer les fichiers : `{modèle}_{format}_{variation}_{timestamp}.png`
- Utiliser les valeurs EXACTES des singleSelect d'Airtable
- NE PAS générer sans confirmation de l'utilisateur
- Varier les modificateurs de prompt entre les variations (eclairage, angle, ambiance)
