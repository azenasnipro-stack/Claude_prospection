---
name: weekly
description: Revue hebdomadaire complete. Metriques de la semaine, apprentissages, ajustements, synthese memoire. Rituel du lundi.
trigger_keywords:
  - weekly
  - revue hebdo
  - revue semaine
  - bilan semaine
  - rituel hebdo
  - weekly review
related_skills:
  - dashboard
  - report
  - google-perf
  - meta-perf
  - memory-save
  - gtm-roadmap
---

# Weekly Review - Revue hebdomadaire

Rituel hebdomadaire : metriques, apprentissages, ajustements, synthese memoire.

## Quand activer

- L'utilisateur tape `/weekly`
- Lundi matin (rituel recommande)
- L'utilisateur veut faire le point sur sa semaine

## Pre-requis

```
1. Lire memory/brain.md -> contexte global
2. Lire memory/operational/config.md -> IDs Airtable
3. Lire memory/operational/ads-config.md -> Config ads
4. Lire memory/synthesis/weekly-synthesis.md -> synthese precedente
```

## Workflow

### Etape 1 : Collecte rapide (7 derniers jours)

Recuperer en parallele :

```
1. Leads : nouveaux, contactes, convertis cette semaine
2. Google Ads : depense, clics, conversions, ROAS (LAST_7_DAYS)
3. Meta Ads : depense, impressions, conversions, ROAS (last_7d)
4. Visuels : generes, valides cette semaine
5. Contenu : publies cette semaine
```

### Etape 2 : Rapport de la semaine

```
"=== REVUE HEBDOMADAIRE ===
Semaine du [lundi] au [dimanche]

--- METRIQUES CLES ---

| Metrique | Cette semaine | Semaine precedente | Tendance |
|----------|--------------|-------------------|----------|
| Nouveaux leads | [X] | [X] | [hausse/baisse] |
| Leads contactes | [X] | [X] | |
| Conversions (clients) | [X] | [X] | |
| Depense Google Ads | [X] EUR | [X] EUR | |
| Depense Meta Ads | [X] EUR | [X] EUR | |
| ROAS Google | [X]x | [X]x | |
| ROAS Meta | [X]x | [X]x | |
| Visuels generes | [X] | [X] | |
| Contenus publies | [X] | [X] | |

--- FAITS MARQUANTS ---

Ce qui a bien marche :
- [Fait positif 1]
- [Fait positif 2]

Ce qui n'a pas marche :
- [Point d'attention 1]
- [Point d'attention 2]

--- ALERTES ---
[Si frequence Meta > 3] : Rafraichir les creatives
[Si ROAS < 1] : Campagne non rentable, ajuster
[Si leads non traites > 10] : Pipeline bloque, contacter
[Si aucun contenu publie] : Pipeline contenu inactif"
```

### Etape 3 : Apprentissages

```
"--- APPRENTISSAGES DE LA SEMAINE ---

Qu'est-ce que tu as appris cette semaine ?
(Je note tes observations pour les futures decisions)

Exemples :
- 'Les visuels minimalistes marchent mieux que les photos'
- 'L'audience lookalike 1% est meilleure que les interets'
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

### Etape 4 : Ajustements

```
"--- AJUSTEMENTS RECOMMANDES ---

Cette semaine, je recommande :

1. [Action prioritaire basee sur les metriques]
   Pourquoi : [raison basee sur les donnees]
   Commande : /[skill]

2. [Action secondaire]
   Pourquoi : [raison]
   Commande : /[skill]

3. [Action tertiaire]
   Pourquoi : [raison]
   Commande : /[skill]

Tu veux executer une de ces actions maintenant ?"
```

### Etape 5 : Synthese memoire

```
Mettre a jour memory/synthesis/weekly-synthesis.md :

# Synthese hebdomadaire

## Derniere revue : [date]

### Metriques cles
- Leads pipeline : [X] total ([X] nouveaux cette semaine)
- Depense ads : [X] EUR/semaine
- ROAS moyen : [X]x
- Meilleur canal : [canal]

### Tendances
- [Tendance 1]
- [Tendance 2]

### Apprentissages recents
- [Dernier apprentissage]

### Priorites semaine prochaine
1. [Priorite 1]
2. [Priorite 2]
3. [Priorite 3]
```

### Etape 6 : Plan de la semaine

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

## Regles

- TOUJOURS comparer avec la semaine precedente (tendances)
- TOUJOURS demander les apprentissages de l'utilisateur
- TOUJOURS sauvegarder la synthese dans weekly-synthesis.md
- TOUJOURS proposer 2-3 actions concretes pour la semaine suivante
- NE PAS ecraser weekly-synthesis.md, mettre a jour les sections
- Si c'est la premiere revue, pas de comparaison (indiquer "premiere revue")
- Les couts Google Ads en micros (diviser par 1 000 000)
- Les montants Meta en centimes (diviser par 100)
