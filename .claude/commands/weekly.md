---
description: Revue hebdomadaire complète. Métriques de la semaine, apprentissages, ajustements, synthèse mémoire. Rituel du lundi.
---
# Weekly Review - Revue hebdomadaire

Rituel hebdomadaire : métriques, apprentissages, ajustements, synthèse mémoire.

## Quand activer

- L'utilisateur tape `/weekly`
- Lundi matin (rituel recommandé)
- L'utilisateur veut faire le point sur sa semaine

## Prérequis

```
1. Lire memory/brain.md -> contexte global
2. Lire memory/operational/config.md -> IDs Airtable
3. Lire memory/operational/ads-config.md -> Config ads
4. Lire memory/synthesis/weekly-synthesis.md -> synthèse précédente
```

## Workflow

### Étape 1 : Collecte rapide (7 derniers jours)

Récupérer en parallèle :

```
1. Leads : nouveaux, contactés, convertis cette semaine
2. Google Ads : dépense, clics, conversions, ROAS (LAST_7_DAYS)
3. Meta Ads : dépense, impressions, conversions, ROAS (last_7d)
4. Visuels : générés, validés cette semaine
5. Contenu : publiés cette semaine
```

### Étape 2 : Rapport de la semaine

```
"=== REVUE HEBDOMADAIRE ===
Semaine du [lundi] au [dimanche]

--- MÉTRIQUES CLÉS ---

| Métrique | Cette semaine | Semaine précédente | Tendance |
|----------|--------------|-------------------|----------|
| Nouveaux leads | [X] | [X] | [hausse/baisse] |
| Leads contactés | [X] | [X] | |
| Conversions (clients) | [X] | [X] | |
| Dépense Google Ads | [X] EUR | [X] EUR | |
| Dépense Meta Ads | [X] EUR | [X] EUR | |
| ROAS Google | [X]x | [X]x | |
| ROAS Meta | [X]x | [X]x | |
| Visuels générés | [X] | [X] | |
| Contenus publiés | [X] | [X] | |

--- FAITS MARQUANTS ---

Ce qui a bien marché :
- [Fait positif 1]
- [Fait positif 2]

Ce qui n'a pas marché :
- [Point d'attention 1]
- [Point d'attention 2]

--- ALERTES ---
[Si fréquence Meta > 3] : Rafraîchir les créatives
[Si ROAS < 1] : Campagne non rentable, ajuster
[Si leads non traités > 10] : Pipeline bloqué, contacter
[Si aucun contenu publié] : Pipeline contenu inactif"
```

### Étape 3 : Apprentissages

```
"--- APPRENTISSAGES DE LA SEMAINE ---

Qu'est-ce que tu as appris cette semaine ?
(Je note tes observations pour les futures décisions)

Exemples :
- 'Les visuels minimalistes marchent mieux que les photos'
- 'L'audience lookalike 1% est meilleure que les intérêts'
- 'Les posts LinkedIn le mardi matin ont plus d'engagement'

Tape tes observations ou 'passer'."
```

Si l'utilisateur donne des observations, les sauvegarder :
```
Ajouter dans memory/knowledge/lessons.md :

## Semaine du [date]
- [Observation 1]
- [Observation 2]
```

### Étape 4 : Ajustements

```
"--- AJUSTEMENTS RECOMMANDÉS ---

Cette semaine, je recommande :

1. [Action prioritaire basée sur les métriques]
   Pourquoi : [raison basée sur les données]
   Commande : /[skill]

2. [Action secondaire]
   Pourquoi : [raison]
   Commande : /[skill]

3. [Action tertiaire]
   Pourquoi : [raison]
   Commande : /[skill]

Tu veux exécuter une de ces actions maintenant ?"
```

### Étape 5 : Synthèse mémoire

```
Mettre à jour memory/synthesis/weekly-synthesis.md :

# Synthèse hebdomadaire

## Dernière revue : [date]

### Métriques clés
- Leads pipeline : [X] total ([X] nouveaux cette semaine)
- Dépense ads : [X] EUR/semaine
- ROAS moyen : [X]x
- Meilleur canal : [canal]

### Tendances
- [Tendance 1]
- [Tendance 2]

### Apprentissages récents
- [Dernier apprentissage]

### Priorités semaine prochaine
1. [Priorité 1]
2. [Priorité 2]
3. [Priorité 3]
```

### Étape 6 : Plan de la semaine

```
"--- PLAN SEMAINE PROCHAINE ---

Lundi : [action 1]
Mardi : [action 2]
Mercredi : [action 3]
Jeudi : [action 4]
Vendredi : [action 5]

Rappel : reviens lundi prochain pour ta prochaine revue (/weekly)

Bonne semaine !"
```

## Règles

- TOUJOURS comparer avec la semaine précédente (tendances)
- TOUJOURS demander les apprentissages de l'utilisateur
- TOUJOURS sauvegarder la synthèse dans weekly-synthesis.md
- TOUJOURS proposer 2-3 actions concrètes pour la semaine suivante
- NE PAS écraser weekly-synthesis.md, mettre à jour les sections
- Si c'est la première revue, pas de comparaison (indiquer "première revue")
- Les coûts Google Ads en micros (diviser par 1 000 000)
- Les montants Meta en centimes (diviser par 100)
