---
description: Creer une miniature YouTube avec Canva. Genere un design 1920x1080 dans le style du projet existant via le MCP Canva, avec titre accrocheur et couleurs de marque.
---
# Thumbnail - Generateur de miniatures YouTube via Canva

Creer des miniatures YouTube professionnelles directement depuis Claude Code en utilisant le MCP Canva.

## Quand activer

- L'utilisateur tape `/thumbnail`
- L'utilisateur demande de creer une miniature YouTube
- L'utilisateur veut generer un visuel pour une video YouTube

## Prerequis

```
1. Lire memory/identity/brand.md -> couleurs, style, ton
   Si vide ou "[A CONFIGURER]" -> "Lance /brief d'abord pour definir ton identite visuelle."

2. Lire memory/operational/config.md -> verifier si Canva est configure

3. Verifier que le MCP Canva est connecte :
   - Tester un appel simple (search-designs ou generate-design)
   - Si erreur auth -> "Connecte-toi a Canva via https://www.canva.com/ai-connector/ puis relance."
```

## Projet Canva de reference

Le projet principal de miniatures YouTube existe deja dans Canva :

- **Design ID** : `DAG3_Hdg1GM`
- **Titre** : "MINIATURE YOUTUBE"
- **Pages** : 49 miniatures existantes
- **Dimensions** : 1920 x 1080 pixels (16:9)
- **Lien edition** : https://www.canva.com/d/SHNGDiCZutoBWBS

Utiliser `get-design-content` et `get-design-pages` sur ce projet pour s'inspirer du style existant AVANT de generer.

## Style des miniatures (analyse du projet existant)

### Structure recurrente
- **Mot-cle d'action en haut** : verbe ou label en majuscules ("TRANSFORME", "CONNECTE", "MINI-FORMATION", "Q&A")
- **Sujet principal en gros** : le theme central en police bold tres visible (ex: "Claude Code", "Micro-SaaS", "Cursor")
- **Chiffre accrocheur** : souvent un chiffre gros et mis en avant ("7 Micro-SaaS", "5 Astuces")
- **Complement en dessous** : sous-titre ou contexte ("en machine a leads", "a lancer en 2026", "en Vibe Coding")
- **Symbole "+"** : utilise comme element graphique decoratif recurrent

### Themes recurrents
- Micro-SaaS, Vibe Coding, IA, Claude Code, LinkedIn, outils dev, automatisation

### Format titre type
```
[ACTION/LABEL en majuscules]
[Sujet principal en gros]
[Complement/benefice]
```

Exemples reels :
- "TRANSFORME | Claude Code | en machine a leads"
- "MINI-FORMATION | SaaS IA | en Vibe Coding"
- "7 | Micro-SaaS | a lancer en 2026"
- "5 | Astuces | pour maitriser Cursor"
- "CONNECTE | Google | CLI Claude Code"

## Format miniature YouTube

- **Dimensions** : 1920 x 1080 pixels (ratio 16:9) - MEME FORMAT que le projet existant
- **Taille max** : 2 Mo
- **Formats export** : PNG
- **Zone de securite** : eviter le texte dans le coin inferieur droit (timestamp video)

## Workflow

### Etape 1 : Briefing de la miniature

```
"Quelle miniature tu veux creer ?

Donne-moi :
a) Le titre/sujet de ta video
b) L'emotion principale (curiosite, choc, joie, urgence, mystere...)
c) Le texte a afficher (structure: ACTION + SUJET + COMPLEMENT)

Optionnel :
d) Une photo/image de reference a integrer
e) Un style particulier (ou on garde ton style habituel)

Exemple : 'Video sur Claude Code pour le marketing - emotion: curiosite - texte: TRANSFORME / Claude Code / en machine a leads'"
```

### Etape 2 : Analyse du style existant

AVANT de proposer des concepts :

```
1. Consulter les dernieres miniatures du projet de reference :
   mcp__claude_ai_Canva__get-design-pages(design_id="DAG3_Hdg1GM", limit=5)
   mcp__claude_ai_Canva__get-design-content(design_id="DAG3_Hdg1GM", pages=[dernières pages])

2. Identifier les elements visuels recurrents :
   - Palette de couleurs dominante
   - Style typographique
   - Disposition des elements
   - Elements graphiques ("+", icones, formes)
```

### Etape 3 : Proposition de concept

Generer 2-3 concepts de miniature inspires du style existant :

```
"En m'inspirant de tes miniatures actuelles, voici mes propositions :

CONCEPT 1 - [Nom]
- Label : [MOT ACTION en majuscules]
- Texte principal : [sujet en gros]
- Sous-texte : [complement]
- Style : [coherent avec le projet existant]

CONCEPT 2 - [Nom]
- ...

CONCEPT 3 - [Nom]
- ...

Quel concept te plait ? (1/2/3 ou donne-moi une autre idee)"
```

### Etape 4 : Generation via Canva MCP

Une fois le concept valide :

```
1. Generer le design avec le MCP Canva :

   mcp__claude_ai_Canva__generate-design(
     query: "YouTube thumbnail 1920x1080, style matching existing project:
       - [Label action en majuscules] en haut
       - [Sujet principal] en tres gros, police bold
       - [Complement] en dessous
       - Elements graphiques: symbole +, formes geometriques
       - Couleurs de marque (depuis brand.md)
       - Style professionnel tech/SaaS
       - Fond sombre ou gradie avec contraste fort sur le texte
       - Pas de texte en bas a droite"
   )

2. Convertir en design editable :
   mcp__claude_ai_Canva__create-design-from-candidate(jobId, candidateId)

3. Si des modifications sont necessaires :
   a) mcp__claude_ai_Canva__start-editing-transaction(designId)
   b) mcp__claude_ai_Canva__perform-editing-operations(transactionId, operations)
      - replace_text : modifier les textes
   c) mcp__claude_ai_Canva__commit-editing-transaction(transactionId)
```

### Etape 5 : Ajustements

```
"Voici ta miniature :

[Afficher le design via get-design-thumbnail]

Design Canva : [lien edit_url vers le design]

Qu'est-ce que tu veux faire ?
a) Valider et exporter en PNG
b) Modifier le texte
c) Changer les couleurs
d) Refaire completement
e) Generer des variations (A/B test)
f) Editer directement dans Canva (lien)"
```

### Etape 6 : Export et sauvegarde

```
1. Exporter en PNG haute qualite :
   mcp__claude_ai_Canva__export-design(designId, format: "png")

2. Sauvegarder localement :
   - Dossier : generated/thumbnails/
   - Nom : thumbnail_{sujet}_{date}.png

3. Sauvegarder dans Airtable (table Visuels) :
   mcp__airtable__create_record(
     baseId, tableId,
     fields: {
       "Nom": "Thumbnail - {titre video}",
       "Type": "Image",
       "Prompt": concept_description,
       "Format": "landscape",
       "Statut": "Genere",
       "Date creation": date_jour
     }
   )

4. Organiser dans Canva :
   - Chercher le dossier "YouTube Thumbnails" : mcp__claude_ai_Canva__search-folders(query="YouTube")
   - Si pas de dossier : mcp__claude_ai_Canva__create-folder(name="YouTube Thumbnails")
   - Ranger : mcp__claude_ai_Canva__move-item-to-folder(itemId, folderId)
```

### Etape 7 : Variations A/B (optionnel)

Si l'utilisateur veut tester plusieurs versions :

```
"Je vais creer [N] variations en gardant ton style :

Variation A : [description - ex: label different, meme structure]
Variation B : [description - ex: couleurs inversees]
Variation C : [description - ex: chiffre mis en avant]

Chaque variation garde la meme structure mais change :
- Le label d'action
- Les couleurs dominantes
- La mise en avant (chiffre vs texte)

On genere les [N] variations ?"
```

Pour chaque variation :
1. mcp__claude_ai_Canva__generate-design avec un prompt adapte
2. mcp__claude_ai_Canva__create-design-from-candidate
3. mcp__claude_ai_Canva__export-design en PNG
4. Sauvegarder localement et dans Airtable

## Regles

- TOUJOURS utiliser le format 1920x1080 (meme format que le projet existant)
- TOUJOURS consulter le projet de reference (DAG3_Hdg1GM) pour s'inspirer du style
- TOUJOURS suivre la structure : ACTION + SUJET + COMPLEMENT
- TOUJOURS enrichir le design avec les couleurs de brand.md
- TOUJOURS proposer 2-3 concepts avant de generer
- TOUJOURS exporter en PNG (meilleure qualite pour YouTube)
- TOUJOURS sauvegarder localement dans generated/thumbnails/ ET dans Airtable
- TOUJOURS organiser dans un dossier Canva dedie
- NE PAS mettre de texte en bas a droite de l'image (zone timestamp)
- NE PAS depasser la structure 3 niveaux de texte (action/sujet/complement)
- NE PAS generer sans validation du concept par l'utilisateur
- LIMITER a 3 couleurs max par miniature
- Si l'utilisateur fournit une photo, utiliser mcp__claude_ai_Canva__upload-asset-from-url pour l'integrer
