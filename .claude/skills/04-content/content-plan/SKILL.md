---
name: content-plan
description: Planifier un calendrier editorial sur 1 a 4 semaines. Mix de formats, themes bases sur les piliers de valeur, cadence adaptee au temps disponible.
trigger_keywords:
  - content plan
  - calendrier editorial
  - planifier contenu
  - planning
  - quoi publier
  - idees contenu
related_skills:
  - post
  - carousel
  - repurpose
  - positioning
  - ad-copy
---

# Content Plan - Calendrier Editorial

Planifier un calendrier editorial structure.

## Quand activer

- L'utilisateur tape `/content-plan`
- L'utilisateur demande quoi publier ou un planning de contenu

## Pre-requis

```
1. Lire memory/identity/persona.md -> ton, expertise
2. Lire memory/identity/offer.md -> piliers de valeur, positionnement
3. Lire memory/identity/icp.md -> audience cible, problemes
```

## Workflow

### Etape 1 : Parametres

```
"On va planifier ton contenu. Quelques questions :

Question 1 : Sur quelle periode ?
a) 1 semaine (test)
b) 2 semaines
c) 4 semaines (recommande)

Question 2 : Combien de publications par semaine ?
a) 2 (minimum viable)
b) 3 (bon rythme)
c) 5 (une par jour ouvre)

Question 3 : Quels formats tu veux utiliser ?
a) Posts texte uniquement
b) Posts + carrousels
c) Posts + carrousels + articles
d) Tout (posts, carrousels, videos scripts, articles)"
```

### Etape 2 : Definir les piliers de contenu

Si offer.md a des piliers de valeur, les utiliser. Sinon :

```
"Tout bon contenu tourne autour de 3-4 piliers. Voici ce que je te propose :

Pilier 1 : [Expertise principale] (40% du contenu)
   -> Eduquer sur ton domaine, montrer ta competence

Pilier 2 : [Coulisses / Authenticite] (25% du contenu)
   -> Partager ton parcours, tes lecons, tes echecs

Pilier 3 : [Social proof / Resultats] (20% du contenu)
   -> Etudes de cas, temoignages, avant/apres

Pilier 4 : [Engagement / Interaction] (15% du contenu)
   -> Questions, sondages, debats, tendances

Ca te convient ? Tu veux ajuster ?"
```

### Etape 3 : Generer le calendrier

```
"=== CALENDRIER EDITORIAL - [periode] ===

SEMAINE 1 :
| Jour | Format | Pilier | Sujet | Hook |
|------|--------|--------|-------|------|
| Lundi | Post texte | Expertise | [sujet] | [hook en 1 ligne] |
| Mercredi | Carrousel | Coulisses | [sujet] | [hook en 1 ligne] |
| Vendredi | Post texte | Engagement | [sujet] | [hook en 1 ligne] |

SEMAINE 2 :
| Jour | Format | Pilier | Sujet | Hook |
|------|--------|--------|-------|------|
...

STATS DU PLAN :
- Total : [X] publications
- Posts texte : [X] | Carrousels : [X]
- Par pilier : Expertise [X] | Coulisses [X] | Social proof [X] | Engagement [X]

Tu veux :
a) Valider et sauvegarder
b) Modifier des sujets
c) Changer la repartition
d) Commencer a ecrire le premier post (/post)"
```

### Etape 4 : Sauvegarder

Inserer chaque contenu planifie dans la table Contenu :

```
Pour chaque publication :
  mcp__airtable__create_record(
    baseId, tableId=contenu_table_id,
    fields: {
      "Titre": sujet_court,
      "Type": format,
      "Statut": "Planifie",
      "Contenu": hook + notes,
      "Plateforme": "LinkedIn",
      "Date publication": date_prevue
    }
  )
```

### Etape 5 : Prochaines etapes

```
"Calendrier sauvegarde dans ton CRM !

Pour commencer a produire :
- /post : ecrire le post de [jour]
- /carousel : creer le carrousel de [jour]
- /repurpose : transformer un contenu en plusieurs formats

Astuce : programme 30 min chaque dimanche soir pour preparer la semaine."
```

## Regles

- TOUJOURS alterner les piliers (pas 3 posts expertise d'affilee)
- TOUJOURS varier les formats dans la semaine
- TOUJOURS inclure au moins 1 post engagement par semaine
- NE PAS planifier plus que ce que l'utilisateur peut produire
- Jours optimaux LinkedIn : mardi, mercredi, jeudi
- TOUJOURS proposer de commencer a ecrire le premier contenu
