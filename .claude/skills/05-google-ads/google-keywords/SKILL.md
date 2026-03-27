---
name: google-keywords
description: Recherche et analyse de mots-cles Google Ads. Volume, concurrence, CPC estime, suggestions de groupes d'annonces.
trigger_keywords:
  - google keywords
  - mots cles
  - keyword research
  - recherche mots cles
  - mots cles google
related_skills:
  - google-campaign
  - google-ads-setup
  - ad-copy
  - icp
---

# Google Keywords - Recherche de mots-cles

Recherche et analyse de mots-cles pour Google Ads.

## Quand activer

- L'utilisateur tape `/google-keywords`
- L'utilisateur demande de trouver des mots-cles Google

## Pre-requis

```
1. Verifier Google Ads connecte
2. Lire memory/identity/offer.md -> offre, benefices
3. Lire memory/identity/icp.md -> problemes du client ideal
```

## Workflow

### Etape 1 : Comprendre l'intention

```
"Qu'est-ce que tu vends/proposes et a qui ?

Question 1 : Decris ton offre en 1 phrase
Question 2 : Quels mots un client utiliserait pour te trouver sur Google ?
             (Donne 3-5 exemples)
Question 3 : Quelle zone geographique cibler ?"
```

### Etape 2 : Generer les mots-cles

A partir des mots-cles seeds, generer des variantes :

```
Categories de mots-cles :

1. INTENTION D'ACHAT (haute valeur) :
   - "[service] + [ville]"
   - "meilleur [service]"
   - "[service] prix"
   - "acheter [produit]"
   - "[service] devis"

2. PROBLEME (conscience du besoin) :
   - "comment [resoudre probleme]"
   - "[probleme] solution"
   - "pourquoi [symptome du probleme]"

3. COMPARAISON (evaluation) :
   - "[service] vs [alternative]"
   - "[service] avis"
   - "alternative a [concurrent]"

4. MARQUE (si applicable) :
   - "[nom entreprise]"
   - "[nom produit]"
```

### Etape 3 : Analyser avec GAQL

```
Requete GAQL pour les metriques de mots-cles :

SELECT
  keyword_plan_keyword.text,
  keyword_plan_keyword.keyword_plan_ad_group,
  keyword_plan_historical_metrics.avg_monthly_searches,
  keyword_plan_historical_metrics.competition,
  keyword_plan_historical_metrics.low_top_of_page_bid_micros,
  keyword_plan_historical_metrics.high_top_of_page_bid_micros
FROM keyword_plan_keyword
```

Si les metriques ne sont pas disponibles via le MCP, estimer basees sur l'experience :

```
| Mot-cle | Volume estime | Concurrence | CPC estime | Intention |
|---------|--------------|-------------|------------|-----------|
| [mot-cle 1] | Eleve | Forte | 2-5 EUR | Achat |
| [mot-cle 2] | Moyen | Moyenne | 1-3 EUR | Probleme |
| [mot-cle 3] | Faible | Faible | 0.5-1 EUR | Info |
```

### Etape 4 : Regrouper en ad groups

```
"Voici ta liste de mots-cles organisee :

GROUPE 1 : [Theme - Intention haute]
Mots-cles : [5-8 mots-cles]
Volume total estime : [X]/mois
CPC moyen : [X] EUR

GROUPE 2 : [Theme - Probleme]
Mots-cles : [5-8 mots-cles]
Volume total estime : [X]/mois
CPC moyen : [X] EUR

MOTS-CLES NEGATIFS SUGGERES :
- gratuit, free
- emploi, job, recrutement
- formation, cours
- [specifiques au secteur]

BUDGET RECOMMANDE :
- Pour tester : [X] EUR/jour (couvre le groupe 1)
- Pour scaler : [X] EUR/jour (tous les groupes)

Tu veux utiliser ces mots-cles pour creer une campagne ?"
```

### Etape 5 : Suite

```
"Mots-cles prets !

- /google-campaign : creer la campagne avec ces mots-cles
- /ad-copy : ecrire les annonces pour chaque groupe
- /google-perf : analyser les performances apres le lancement"
```

## Regles

- TOUJOURS organiser par groupes thematiques (pas un seul gros groupe)
- TOUJOURS inclure des mots-cles negatifs
- TOUJOURS estimer le budget necessaire
- PRIVILEGIER les mots-cles d'intention d'achat pour commencer
- MATCH TYPE recommande : Phrase match (equilibre volume/precision)
- NE PAS depasser 15-20 mots-cles par groupe d'annonces
- Les CPC sont en micros dans l'API (diviser par 1 000 000)
