---
description: Recherche et analyse de mots-clés Google Ads. Volume, concurrence, CPC estimé, suggestions de groupes d'annonces.
---
# Google Keywords - Recherche de mots-clés

Recherche et analyse de mots-clés pour Google Ads.

## Quand activer

- L'utilisateur tape `/google-keywords`
- L'utilisateur demande de trouver des mots-clés Google

## Prérequis

```
1. Vérifier Google Ads connecté
2. Lire memory/identity/offer.md -> offre, bénéfices
3. Lire memory/identity/persona.md (section Client Idéal) -> problèmes du client idéal
```

## Workflow

### Étape 1 : Comprendre l'intention

```
"Qu'est-ce que tu vends/proposes et à qui ?

Question 1 : Décris ton offre en 1 phrase
Question 2 : Quels mots un client utiliserait pour te trouver sur Google ?
             (Donne 3-5 exemples)
Question 3 : Quelle zone géographique cibler ?"
```

### Étape 2 : Générer les mots-clés

À partir des mots-clés seeds, générer des variantes :

```
Catégories de mots-clés :

1. INTENTION D'ACHAT (haute valeur) :
   - "[service] + [ville]"
   - "meilleur [service]"
   - "[service] prix"
   - "acheter [produit]"
   - "[service] devis"

2. PROBLÈME (conscience du besoin) :
   - "comment [résoudre problème]"
   - "[problème] solution"
   - "pourquoi [symptôme du problème]"

3. COMPARAISON (évaluation) :
   - "[service] vs [alternative]"
   - "[service] avis"
   - "alternative à [concurrent]"

4. MARQUE (si applicable) :
   - "[nom entreprise]"
   - "[nom produit]"
```

### Étape 3 : Analyser avec GAQL

```
Requête GAQL pour les métriques de mots-clés :

SELECT
  keyword_plan_keyword.text,
  keyword_plan_keyword.keyword_plan_ad_group,
  keyword_plan_historical_metrics.avg_monthly_searches,
  keyword_plan_historical_metrics.competition,
  keyword_plan_historical_metrics.low_top_of_page_bid_micros,
  keyword_plan_historical_metrics.high_top_of_page_bid_micros
FROM keyword_plan_keyword
```

Si les métriques ne sont pas disponibles via le MCP, estimer basées sur l'expérience :

```
| Mot-clé | Volume estimé | Concurrence | CPC estimé | Intention |
|---------|--------------|-------------|------------|-----------|
| [mot-clé 1] | Élevé | Forte | 2-5 EUR | Achat |
| [mot-clé 2] | Moyen | Moyenne | 1-3 EUR | Problème |
| [mot-clé 3] | Faible | Faible | 0.5-1 EUR | Info |
```

### Étape 4 : Regrouper en ad groups

```
"Voici ta liste de mots-clés organisée :

GROUPE 1 : [Thème - Intention haute]
Mots-clés : [5-8 mots-clés]
Volume total estimé : [X]/mois
CPC moyen : [X] EUR

GROUPE 2 : [Thème - Problème]
Mots-clés : [5-8 mots-clés]
Volume total estimé : [X]/mois
CPC moyen : [X] EUR

MOTS-CLÉS NÉGATIFS SUGGÉRÉS :
- gratuit, free
- emploi, job, recrutement
- formation, cours
- [spécifiques au secteur]

BUDGET RECOMMANDÉ :
- Pour tester : [X] EUR/jour (couvre le groupe 1)
- Pour scaler : [X] EUR/jour (tous les groupes)

Tu veux utiliser ces mots-clés pour créer une campagne ?"
```

### Étape 5 : Suite

```
"Mots-clés prêts !

- /google-campaign : créer la campagne avec ces mots-clés
- /ad-copy : écrire les annonces pour chaque groupe
- /google-perf : analyser les performances après le lancement"
```

## Règles

- TOUJOURS organiser par groupes thématiques (pas un seul gros groupe)
- TOUJOURS inclure des mots-clés négatifs
- TOUJOURS estimer le budget nécessaire
- PRIVILÉGIER les mots-clés d'intention d'achat pour commencer
- MATCH TYPE recommandé : Phrase match (équilibre volume/précision)
- NE PAS dépasser 15-20 mots-clés par groupe d'annonces
- Les CPC sont en micros dans l'API (diviser par 1 000 000)
