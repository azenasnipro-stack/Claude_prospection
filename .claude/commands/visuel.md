---
description: Générer un visuel publicitaire via OpenRouter. Enrichit le prompt avec le brief créatif et sauvegarde dans Airtable + localement.
---
# Visuel Generate - Générateur de visuels publicitaires

Générer un visuel publicitaire professionnel via OpenRouter (Gemini).

## Quand activer

- L'utilisateur tape `/visuel`
- L'utilisateur demande de générer/créer un visuel ou une image

## Prérequis

```
1. Lire memory/identity/brand.md -> couleurs, style, ton, éléments visuels
   Si vide ou "[À CONFIGURER]" -> "Lance /brief d'abord pour définir ton identité visuelle."

2. Lire memory/operational/config.md -> Base ID Airtable, Table Visuels ID

3. Vérifier OPENROUTER_API_KEY : echo $OPENROUTER_API_KEY
   Si vide -> "Configure ta clé API : export OPENROUTER_API_KEY='ta-clé' (https://openrouter.ai/keys)"
```

## Workflow

### Étape 1 : Choix du prompt

```
"Quel visuel tu veux générer ?

Option A : Décris ce que tu veux en quelques mots
           Exemple : 'une personne travaillant sur son laptop dans un café lumineux'

Option B : Laisse-moi te proposer des idées basées sur ton brief créatif

Option C : Générer un visuel pour une campagne existante
           (je m'inspire de l'offre et de l'ICP)"
```

Si Option B, générer 3-4 suggestions basées sur `brand.md` + `offer.md` + `icp.md` :
```
"Voici quelques idées pour [marque] :

1. [Suggestion lifestyle basée sur le public cible]
2. [Suggestion produit/service basée sur l'offre]
3. [Suggestion branding basée sur les couleurs et le ton]
4. [Suggestion émotion basée sur le problème de l'ICP]

Choisis un numéro ou donne-moi ta propre idée."
```

### Étape 2 : Choix du modèle et format

```
"Quel modèle ?
a) Gemini Flash (gratuit) - Rapide, bon pour la plupart des visuels (recommandé)
b) Gemini Pro - Qualité max, compositions complexes

Quel format ?
a) Carré 1080x1080 - Feed Facebook/Instagram (recommandé)
b) Paysage 1200x628 - Facebook link ads / Google Display
c) Story 1080x1920 - Stories/Reels Instagram"
```

Par défaut : Gemini Flash + square.

### Étape 3 : Enrichissement du prompt

TOUJOURS enrichir le prompt utilisateur avec le brief créatif (brand.md).

```
Prompt enrichi = prompt utilisateur + enrichissement automatique

Enrichissement à ajouter :
- Style : "{style} photography/illustration"
- Ton : "{ton} aesthetic"
- Couleurs : "featuring {couleurs} color palette"
- Qualité : "professional commercial quality, suitable for social media advertising"
- Format : "aspect ratio [format] at [dimensions]"
- Éléments obligatoires depuis brand.md
- Negative prompt implicite : exclure les éléments "à éviter" du brief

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
On génère ? (oui / modifier)"
```

### Étape 4 : Génération

```
1. Déterminer la campagne :
   - Si spécifiée par l'utilisateur : utiliser celle-là
   - Sinon : "Sans campagne" ou demander

2. Appeler OpenRouter :
   curl -X POST "https://openrouter.ai/api/v1/chat/completions" \
     -H "Authorization: Bearer $OPENROUTER_API_KEY" \
     -H "Content-Type: application/json" \
     -d '{
       "model": "google/gemini-3.1-flash-image-preview",
       "messages": [{"role": "user", "content": "[prompt enrichi]"}],
       "modalities": ["text", "image"]
     }'

   IMPORTANT :
   - Le modèle DOIT être "google/gemini-3.1-flash-image-preview" (les anciens modèles ne fonctionnent plus)
   - L'ordre des modalities DOIT être ["text", "image"] (pas ["image", "text"])
   - NE PAS ajouter "response_format" (pas supporté pour la génération d'image)

3. Extraire l'image de la réponse :
   L'image est retournée dans `message.images[0]["image_url"]["url"]` sous forme de data URI :
   `data:image/jpeg;base64,[BASE64_DATA]`
   - Extraire la partie base64 APRÈS la virgule
   - Décoder : echo "[BASE64_DATA]" | base64 -d > "chemin/fichier.png"

4. Sauvegarder localement :
   - Dossier : generated/{campagne}/{format}/
   - Nom : {modèle}_{format}_{timestamp}.png

5. Sauvegarder dans Airtable (table Visuels) - EN 3 ÉTAPES :

   a) Créer le record avec les champs texte :
   mcp__airtable__create_record(
     baseId, tableId,
     fields: {
       "Nom": "{modèle}_{format}_{date}",
       "Type": "Image",
       "Prompt": prompt_enrichi,
       "Format": format_utilisé,
       "Statut": "Généré",
       "Date création": date_jour
     }
   )
   -> Récupérer le recordId retourné

   b) Uploader l'image sur un hébergeur public pour obtenir une URL :
   curl -X POST "https://freeimage.host/api/1/upload" \
     -F "key=6d207e02198a847aa98d0a2a901485a5" \
     -F "source=@chemin/fichier.png" \
     -F "format=json"
   -> Récupérer l'URL de l'image dans la réponse JSON (champ image.url)

   c) Attacher le fichier au record Airtable via l'URL publique :
   mcp__airtable__update_records(baseId, tableId, [
     {"id": recordId, "fields": {"Fichier": [{"url": "URL_PUBLIQUE", "filename": "nom.png"}]}}
   ])

   NOTE: mcp__airtable__upload_attachment ne fonctionne PAS pour les images > 1Mo
   (la taille base64 dépasse la limite des paramètres MCP). Toujours utiliser
   la méthode URL publique ci-dessus.
```

### Étape 5 : Aperçu et décision

```
"Voici ton visuel :

[Afficher l'image via Read]

Modèle : [modèle] | Format : [format]
Fichier : generated/[campagne]/[format]/[nom].png

Qu'est-ce que tu veux faire ?
a) Valider (statut -> Validé)
b) Rejeter et régénérer (même prompt, nouveau résultat)
c) Modifier le prompt et régénérer
d) Générer des variations (/visuel-batch)
e) Utiliser dans une campagne (/meta-campaign ou /google-campaign)"
```

### Étape 6 : Modèles OpenRouter référence

| Modèle | Model ID | Usage |
|--------|----------|-------|
| Gemini Flash | `google/gemini-3.1-flash-image-preview` | Rapide, polyvalent (par défaut) |

## Règles

- TOUJOURS enrichir le prompt avec le brief créatif (brand.md)
- TOUJOURS inclure le format/dimensions souhaités dans le prompt (pas de paramètre image_size avec OpenRouter)
- TOUJOURS sauvegarder localement dans generated/ ET dans Airtable
- TOUJOURS montrer l'aperçu après génération
- Nommer les fichiers : `{modèle}_{format}_{timestamp}.png`
- Utiliser les valeurs EXACTES des singleSelect d'Airtable
- NE PAS générer sans confirmation de l'utilisateur
