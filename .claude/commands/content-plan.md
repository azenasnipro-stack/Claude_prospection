---
description: Planifier un calendrier editorial sur 1 a 4 semaines. Mix de formats, themes basés sur les piliers de valeur, cadence adaptee au temps disponible.
---
# Content Plan - Calendrier Editorial

Planifier un calendrier editorial structure.

## Quand activer

- L'utilisateur tape `/content-plan`
- L'utilisateur demande quoi publier ou un planning de contenu

## Prérequis

```
1. Lire memory/identity/persona.md -> ton, expertise
2. Lire memory/identity/offer.md -> piliers de valeur, positionnement
3. Lire memory/identity/persona.md (section Client Ideal) -> audience cible, problèmes
```

## Workflow

### Étape 1 : Paramètres

```
"On va planifier ton contenu. Quelques questions :

Question 1 : Sur quelle période ?
a) 1 semaine (test)
b) 2 semaines
c) 4 semaines (recommandé)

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

### Étape 2 : Définir les piliers de contenu

Si offer.md a des piliers de valeur, les utiliser. Sinon :

```
"Tout bon contenu tourne autour de 3-4 piliers. Voici ce que je te propose :

Pilier 1 : [Expertise principale] (40% du contenu)
   -> Eduquer sur ton domaine, montrer ta compétence

Pilier 2 : [Coulisses / Authenticite] (25% du contenu)
   -> Partager ton parcours, tes leçons, tes échecs

Pilier 3 : [Social proof / Résultats] (20% du contenu)
   -> Etudes de cas, témoignages, avant/apres

Pilier 4 : [Engagement / Interaction] (15% du contenu)
   -> Questions, sondages, debats, tendances

Ça te convient ? Tu veux ajuster ?"
```

### Étape 3 : Générer le calendrier

```
"=== CALENDRIER EDITORIAL - [période] ===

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
c) Changer la répartition
d) Commencer a écrire le premier post (/post)"
```

### Étape 4 : Sauvegarder

Inserer chaque contenu planifié dans la table Contenu :

```
Pour chaque publication :
  mcp__airtable__create_record(
    baseId, tableId=contenu_table_id,
    fields: {
      "Titre": sujet_court,
      "Type": format,
      "Statut": "Planifié",
      "Contenu": hook + notes,
      "Plateforme": "LinkedIn",
      "Date publication": date_prevue
    }
  )
```

### Étape 5 : Prochaines étapes

```
"Calendrier sauvegardé dans ton CRM !

Pour commencer a produire :
- /post : écrire le post de [jour]
- /carousel : créer le carrousel de [jour]
- /repurpose : transformer un contenu en plusieurs formats

Astuce : programme 30 min chaque dimanche soir pour préparer la semaine."
```

## Règles

- TOUJOURS alterner les piliers (pas 3 posts expertise d'affilée)
- TOUJOURS varier les formats dans la semaine
- TOUJOURS inclure au moins 1 post engagement par semaine
- NE PAS planifier plus que ce que l'utilisateur peut produire
- Jours optimaux LinkedIn : mardi, mercredi, jeudi
- TOUJOURS proposer de commencer a écrire le premier contenu
