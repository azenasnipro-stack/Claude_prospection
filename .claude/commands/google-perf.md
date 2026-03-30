---
description: Analyser les performances des campagnes Google Ads. CTR, CPC, conversions, ROAS, coût par conversion via GAQL.
---
# Google Performance - Analyse Google Ads

Analyser les performances des campagnes Google Ads via GAQL.

## Quand activer

- L'utilisateur tape `/google-perf`
- L'utilisateur demande les résultats ou performances de ses campagnes Google

## Prérequis

```
1. Vérifier Google Ads connecté : mcp__google-ads__list_accounts()
   Si erreur -> "Google Ads n'est pas connecté. Lance /google-ads-setup d'abord."

2. Lire memory/operational/ads-config.md -> Customer ID
3. Lire memory/operational/campaigns-log.md -> campagnes actives
```

## Workflow

### Étape 1 : Période d'analyse

```
"On va analyser tes performances Google Ads.

Quelle période tu veux analyser ?
a) 7 derniers jours
b) 14 derniers jours
c) 30 derniers jours (recommandé)
d) Ce mois-ci
e) Mois dernier
f) Personnalise (donne-moi les dates)"
```

Mapper vers les segments GAQL :
- a) `LAST_7_DAYS`
- b) `LAST_14_DAYS`
- c) `LAST_30_DAYS`
- d) `THIS_MONTH`
- e) `LAST_MONTH`
- f) `BETWEEN 'YYYY-MM-DD' AND 'YYYY-MM-DD'`

### Étape 2 : Vue d'ensemble du compte

```
Requete GAQL :

SELECT
  metrics.impressions,
  metrics.clicks,
  metrics.cost_micros,
  metrics.conversions,
  metrics.conversions_value,
  metrics.ctr,
  metrics.average_cpc,
  metrics.cost_per_conversion
FROM customer
WHERE segments.date DURING [PERIODE]
```

Afficher :

```
"=== VUE D'ENSEMBLE GOOGLE ADS ===
Période : [dates]

| Métrique | Valeur |
|----------|--------|
| Impressions | [X] |
| Clics | [X] |
| CTR | [X]% |
| CPC moyen | [X] EUR |
| Coût total | [X] EUR |
| Conversions | [X] |
| Coût/conversion | [X] EUR |
| ROAS | [X]x |

Budget dépense : [X] EUR sur [X] EUR prévu ([X]%)"
```

**Rappel** : diviser `cost_micros` par 1 000 000 pour obtenir le montant en EUR.

### Étape 3 : Performance par campagne

```
Requete GAQL :

SELECT
  campaign.name,
  campaign.status,
  campaign.bidding_strategy_type,
  metrics.impressions,
  metrics.clicks,
  metrics.ctr,
  metrics.average_cpc,
  metrics.cost_micros,
  metrics.conversions,
  metrics.cost_per_conversion
FROM campaign
WHERE campaign.status = 'ENABLED'
AND segments.date DURING [PERIODE]
ORDER BY metrics.cost_micros DESC
```

Afficher :

```
"=== PERFORMANCE PAR CAMPAGNE ===

| Campagne | Impressions | Clics | CTR | CPC | Coût | Conv. | Coût/Conv. |
|----------|------------|-------|-----|-----|------|-------|------------|
| [camp 1] | [X] | [X] | [X]% | [X] EUR | [X] EUR | [X] | [X] EUR |
| [camp 2] | [X] | [X] | [X]% | [X] EUR | [X] EUR | [X] | [X] EUR |

MEILLEURE CAMPAGNE : [nom] (meilleur CTR ou meilleur coût/conversion)
A SURVEILLER : [nom] (CTR < 2% ou coût/conversion trop eleve)"
```

### Étape 4 : Performance par groupe d'annonces

```
Requete GAQL :

SELECT
  ad_group.name,
  ad_group.campaign.name,
  ad_group.status,
  metrics.impressions,
  metrics.clicks,
  metrics.ctr,
  metrics.average_cpc,
  metrics.cost_micros,
  metrics.conversions
FROM ad_group
WHERE ad_group.status = 'ENABLED'
AND segments.date DURING [PERIODE]
ORDER BY metrics.cost_micros DESC
```

### Étape 5 : Performance par mot-clé (top 20)

```
Requete GAQL :

SELECT
  keyword_view.resource_name,
  ad_group_criterion.keyword.text,
  ad_group_criterion.keyword.match_type,
  metrics.impressions,
  metrics.clicks,
  metrics.ctr,
  metrics.average_cpc,
  metrics.cost_micros,
  metrics.conversions
FROM keyword_view
WHERE segments.date DURING [PERIODE]
AND metrics.impressions > 0
ORDER BY metrics.cost_micros DESC
LIMIT 20
```

Afficher :

```
"=== TOP MOTS-CLES ===

TOP PERFORMERS (meilleur CTR + conversions) :
1. "[mot-clé]" - CTR [X]%, [X] conversions, CPC [X] EUR
2. "[mot-clé]" - CTR [X]%, [X] conversions, CPC [X] EUR

GASPILLEURS (coût eleve, pas de conversion) :
1. "[mot-clé]" - [X] EUR dépenses, 0 conversion -> A PAUSER ou ajouter en negatif
2. "[mot-clé]" - [X] EUR dépenses, 0 conversion -> A PAUSER ou ajouter en negatif"
```

### Étape 6 : Performance par annonce

```
Requete GAQL :

SELECT
  ad_group_ad.ad.responsive_search_ad.headlines,
  ad_group_ad.ad.responsive_search_ad.descriptions,
  ad_group_ad.ad.final_urls,
  metrics.impressions,
  metrics.clicks,
  metrics.ctr,
  metrics.conversions
FROM ad_group_ad
WHERE ad_group_ad.status = 'ENABLED'
AND segments.date DURING [PERIODE]
ORDER BY metrics.impressions DESC
LIMIT 10
```

### Étape 7 : Diagnostic et recommandations

```
"=== DIAGNOSTIC ===

SANTE GLOBALE : [Bonne / Moyenne / A améliorer]

POINTS FORTS :
- [Ce qui marche bien]

POINTS A AMELIORER :
- [Ce qui ne marche pas]

ACTIONS RECOMMANDEES :
1. [Action prioritaire 1]
2. [Action prioritaire 2]
3. [Action prioritaire 3]

BENCHMARKS DE REFERENCE :
| Métrique | Ton résultat | Benchmark moyen |
|----------|-------------|-----------------|
| CTR Search | [X]% | 3-5% |
| CPC | [X] EUR | Depends du secteur |
| Taux conversion | [X]% | 2-5% |
| Coût/conversion | [X] EUR | Depends de l'offre |

Tu veux optimiser tes campagnes ? Lance /google-optimize"
```

### Étape 8 : Logger dans Airtable

Si une table Campagnes Ads existe, mettre a jour les métriques :

```
mcp__airtable__update_records(
  baseId, tableId=campagnes_table_id,
  records: [{
    id: record_id,
    fields: {
      "Impressions": total_impressions,
      "Clics": total_clics,
      "Dépense": total_cout,
      "Conversions": total_conversions,
      "ROAS": roas
    }
  }]
)
```

### Étape 9 : Suite

```
"Analyse terminée !

Prochaines étapes :
- /google-optimize : obtenir des recommandations détaillées
- /report : rapport complet cross-canal (Google + Meta + LinkedIn)
- /dashboard : vue unifiee de toutes tes métriques
- /weekly : revue hebdomadaire complete"
```

## Règles

- TOUJOURS diviser cost_micros par 1 000 000
- TOUJOURS afficher les benchmarks pour contextualiser
- TOUJOURS identifier les mots-clés gaspilleurs (coût > 0, conversions = 0)
- TOUJOURS identifier la meilleure et la pire campagne
- NE PAS analyser une campagne lancee depuis moins de 48h (période d'apprentissage)
- TOUJOURS proposer des actions concretes (pas juste des constats)
- Si aucune campagne active, proposer /google-campaign
- Mettre a jour Airtable apres chaque analyse
