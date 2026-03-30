---
description: Créer une miniature YouTube avec Canva. Génère un design 1920x1080 dans le style du projet existant via le MCP Canva, avec titre accrocheur et couleurs de marque.
---
# Thumbnail - Générateur de miniatures YouTube via Canva

Créer des miniatures YouTube professionnelles directement depuis Claude Code en utilisant le MCP Canva.

## Quand activer

- L'utilisateur tape `/thumbnail`
- L'utilisateur demande de créer une miniature YouTube
- L'utilisateur veut générer un visuel pour une vidéo YouTube

## Prérequis

```
1. Lire memory/identity/brand.md -> couleurs, style, ton
   Si vide ou "[À CONFIGURER]" -> "Lance /brief d'abord pour définir ton identité visuelle."

2. Lire memory/operational/config.md -> vérifier si Canva est configuré

3. Vérifier que le MCP Canva est connecté :
   - Tester un appel simple (search-designs ou generate-design)
   - Si erreur auth -> "Connecte-toi à Canva via https://www.canva.com/ai-connector/ puis relance."
```

## Projet Canva de référence

Le projet principal de miniatures YouTube existe déjà dans Canva :

- **Design ID** : `DAG3_Hdg1GM`
- **Titre** : "MINIATURE YOUTUBE"
- **Pages** : 49 miniatures existantes
- **Dimensions** : 1920 x 1080 pixels (16:9)
- **Lien édition** : https://www.canva.com/d/SHNGDiCZutoBWBS

Utiliser `get-design-content` et `get-design-pages` sur ce projet pour s'inspirer du style existant AVANT de générer.

## Style des miniatures (analyse du projet existant)

### Structure récurrente
- **Mot-clé d'action en haut** : verbe ou label en majuscules ("TRANSFORME", "CONNECTE", "MINI-FORMATION", "Q&A")
- **Sujet principal en gros** : le thème central en police bold très visible (ex: "Claude Code", "Micro-SaaS", "Cursor")
- **Chiffre accrocheur** : souvent un chiffre gros et mis en avant ("7 Micro-SaaS", "5 Astuces")
- **Complément en dessous** : sous-titre ou contexte ("en machine à leads", "à lancer en 2026", "en Vibe Coding")
- **Symbole "+"** : utilisé comme élément graphique décoratif récurrent

### Thèmes récurrents
- Micro-SaaS, Vibe Coding, IA, Claude Code, LinkedIn, outils dev, automatisation

### Format titre type
```
[ACTION/LABEL en majuscules]
[Sujet principal en gros]
[Complément/bénéfice]
```

Exemples réels :
- "TRANSFORME | Claude Code | en machine à leads"
- "MINI-FORMATION | SaaS IA | en Vibe Coding"
- "7 | Micro-SaaS | à lancer en 2026"
- "5 | Astuces | pour maîtriser Cursor"
- "CONNECTE | Google | CLI Claude Code"

## Format miniature YouTube

- **Dimensions** : 1920 x 1080 pixels (ratio 16:9) - MÊME FORMAT que le projet existant
- **Taille max** : 2 Mo
- **Formats export** : PNG
- **Zone de sécurité** : éviter le texte dans le coin inférieur droit (timestamp video)

## Workflow

### Étape 1 : Briefing de la miniature

```
"Quelle miniature tu veux créer ?

Donne-moi :
a) Le titre/sujet de ta vidéo
b) L'émotion principale (curiosité, choc, joie, urgence, mystère...)
c) Le texte à afficher (structure: ACTION + SUJET + COMPLEMENT)

Optionnel :
d) Une photo/image de référence à intégrer
e) Un style particulier (ou on garde ton style habituel)

Exemple : 'Vidéo sur Claude Code pour le marketing - émotion: curiosité - texte: TRANSFORME / Claude Code / en machine à leads'"
```

### Étape 2 : Analyse du style existant

AVANT de proposer des concepts :

```
1. Consulter les dernières miniatures du projet de référence :
   mcp__claude_ai_Canva__get-design-pages(design_id="DAG3_Hdg1GM", limit=5)
   mcp__claude_ai_Canva__get-design-content(design_id="DAG3_Hdg1GM", pages=[dernières pages])

2. Identifier les éléments visuels récurrents :
   - Palette de couleurs dominante
   - Style typographique
   - Disposition des éléments
   - Éléments graphiques ("+", icônes, formes)
```

### Étape 3 : Proposition de concept

Générer 2-3 concepts de miniature inspirés du style existant :

```
"En m'inspirant de tes miniatures actuelles, voici mes propositions :

CONCEPT 1 - [Nom]
- Label : [MOT ACTION en majuscules]
- Texte principal : [sujet en gros]
- Sous-texte : [complément]
- Style : [cohérent avec le projet existant]

CONCEPT 2 - [Nom]
- ...

CONCEPT 3 - [Nom]
- ...

Quel concept te plaît ? (1/2/3 ou donne-moi une autre idée)"
```

### Étape 4 : Génération via Canva MCP

Une fois le concept validé :

```
1. Générer le design avec le MCP Canva :

   mcp__claude_ai_Canva__generate-design(
     query: "YouTube thumbnail 1920x1080, style matching existing project:
       - [Label action en majuscules] en haut
       - [Sujet principal] en très gros, police bold
       - [Complément] en dessous
       - Éléments graphiques: symbole +, formes géométriques
       - Couleurs de marque (depuis brand.md)
       - Style professionnel tech/SaaS
       - Fond sombre ou gradié avec contraste fort sur le texte
       - Pas de texte en bas à droite"
   )

2. Convertir en design éditable :
   mcp__claude_ai_Canva__create-design-from-candidate(jobId, candidateId)

3. Si des modifications sont nécessaires :
   a) mcp__claude_ai_Canva__start-editing-transaction(designId)
   b) mcp__claude_ai_Canva__perform-editing-operations(transactionId, operations)
      - replace_text : modifier les textes
   c) mcp__claude_ai_Canva__commit-editing-transaction(transactionId)
```

### Étape 5 : Ajustements

```
"Voici ta miniature :

[Afficher le design via get-design-thumbnail]

Design Canva : [lien edit_url vers le design]

Qu'est-ce que tu veux faire ?
a) Valider et exporter en PNG
b) Modifier le texte
c) Changer les couleurs
d) Refaire complètement
e) Générer des variations (A/B test)
f) Éditer directement dans Canva (lien)"
```

### Étape 6 : Export et sauvegarde

```
1. Exporter en PNG haute qualité :
   mcp__claude_ai_Canva__export-design(designId, format: "png")

2. Sauvegarder localement :
   - Dossier : generated/thumbnails/
   - Nom : thumbnail_{sujet}_{date}.png

3. Sauvegarder dans Airtable (table Visuels) :
   mcp__airtable__create_record(
     baseId, tableId,
     fields: {
       "Nom": "Thumbnail - {titre vidéo}",
       "Type": "Image",
       "Prompt": concept_description,
       "Format": "landscape",
       "Statut": "Généré",
       "Date création": date_jour
     }
   )

4. Organiser dans Canva :
   - Chercher le dossier "YouTube Thumbnails" : mcp__claude_ai_Canva__search-folders(query="YouTube")
   - Si pas de dossier : mcp__claude_ai_Canva__create-folder(name="YouTube Thumbnails")
   - Ranger : mcp__claude_ai_Canva__move-item-to-folder(itemId, folderId)
```

### Étape 7 : Variations A/B (optionnel)

Si l'utilisateur veut tester plusieurs versions :

```
"Je vais créer [N] variations en gardant ton style :

Variation A : [description - ex: label différent, même structure]
Variation B : [description - ex: couleurs inversées]
Variation C : [description - ex: chiffre mis en avant]

Chaque variation garde la même structure mais change :
- Le label d'action
- Les couleurs dominantes
- La mise en avant (chiffre vs texte)

On génère les [N] variations ?"
```

Pour chaque variation :
1. mcp__claude_ai_Canva__generate-design avec un prompt adapté
2. mcp__claude_ai_Canva__create-design-from-candidate
3. mcp__claude_ai_Canva__export-design en PNG
4. Sauvegarder localement et dans Airtable

## Règles

- TOUJOURS utiliser le format 1920x1080 (même format que le projet existant)
- TOUJOURS consulter le projet de référence (DAG3_Hdg1GM) pour s'inspirer du style
- TOUJOURS suivre la structure : ACTION + SUJET + COMPLEMENT
- TOUJOURS enrichir le design avec les couleurs de brand.md
- TOUJOURS proposer 2-3 concepts avant de générer
- TOUJOURS exporter en PNG (meilleure qualité pour YouTube)
- TOUJOURS sauvegarder localement dans generated/thumbnails/ ET dans Airtable
- TOUJOURS organiser dans un dossier Canva dédié
- NE PAS mettre de texte en bas à droite de l'image (zone timestamp)
- NE PAS dépasser la structure 3 niveaux de texte (action/sujet/complément)
- NE PAS générer sans validation du concept par l'utilisateur
- LIMITER à 3 couleurs max par miniature
- Si l'utilisateur fournit une photo, utiliser mcp__claude_ai_Canva__upload-asset-from-url pour l'intégrer
