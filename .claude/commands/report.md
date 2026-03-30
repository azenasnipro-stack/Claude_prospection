---
description: Rapport détaillé cross-canal. LinkedIn + Google Ads + Meta Ads + Email. Analyse approfondie, tendances, recommandations stratégiques.
---
# Campaign Report - Rapport cross-canal

Rapport détaillé combinant toutes les sources : LinkedIn, Google Ads, Meta Ads, Email, CRM.

## Quand activer

- L'utilisateur tape `/report`
- L'utilisateur veut un rapport détaillé de ses campagnes

## Prérequis

```
1. Lire memory/operational/config.md -> Base ID Airtable, Table IDs
2. Lire memory/operational/ads-config.md -> Config ads
3. Au moins 2 semaines de donnees pour un rapport significatif
```

## Workflow

### Étape 1 : Période

```
"On va générer un rapport cross-canal.

Quelle période ?
a) 7 derniers jours
b) 14 derniers jours
c) 30 derniers jours (recommandé)
d) Ce mois-ci
e) Mois dernier
f) Personnalise (donne-moi les dates)"
```

### Étape 2 : Collecte exhaustive

Récupérer en parallele toutes les donnees :

```
1. CRM / CONTACTS :
   mcp__airtable__list_records(baseId, tableContactsId)
   - Contacts par source (LinkedIn, Google Ads, Meta Ads, Cold Email, Referral, Inbound)
   - Leads par statut
   - Nouveaux leads sur la période
   - Conversions (Nouveau → Client) sur la période

2. GOOGLE ADS :
   mcp__google-ads__execute_gaql_query(
     "SELECT campaign.name, metrics.impressions, metrics.clicks, metrics.ctr,
             metrics.cost_micros, metrics.conversions, metrics.cost_per_conversion
      FROM campaign
      WHERE segments.date DURING [PERIODE]
      ORDER BY metrics.cost_micros DESC"
   )

3. META ADS :
   mcp__meta-ads__get_account_insights(date_preset ou time_range, fields complets)
   mcp__meta-ads__get_campaign_insights() pour chaque campagne

4. VISUELS :
   mcp__airtable__list_records(baseId, tableVisuelsId)
   - Visuels générés sur la période, coût total

6. CONTENU :
   mcp__airtable__list_records(baseId, tableContenuId)
   - Contenus publies sur la période
```

### Étape 3 : Rapport

```
"====================================
   RAPPORT MARKETING CROSS-CANAL
   Période : [dates]
====================================

--- 1. RESUME EXECUTIF ---

Dépense totale : [X] EUR
Leads générés : [X]
Coût par lead moyen : [X] EUR
Clients gagnes : [X]
ROAS global : [X]x

TENDANCE : [En hausse / Stable / En baisse] vs période précédente

--- 2. ACQUISITION PAR CANAL ---

| Canal | Dépense | Leads | Coût/Lead | Clients | ROAS |
|-------|---------|-------|-----------|---------|------|
| Google Ads | [X] EUR | [X] | [X] EUR | [X] | [X]x |
| Meta Ads | [X] EUR | [X] | [X] EUR | [X] | [X]x |
| LinkedIn (organique) | 0 EUR | [X] | 0 EUR | [X] | - |
| Email | [X] EUR | [X] | [X] EUR | [X] | [X]x |
| Referral | 0 EUR | [X] | 0 EUR | [X] | - |
| TOTAL | [X] EUR | [X] | [X] EUR | [X] | [X]x |

MEILLEUR CANAL : [canal] (meilleur ROAS ou coût/lead)
A AMELIORER : [canal] (pire performance)

--- 3. GOOGLE ADS DETAIL ---

| Campagne | Dépense | Impressions | Clics | CTR | CPC | Conv. | ROAS |
|----------|---------|------------|-------|-----|-----|-------|------|
| [camp 1] | [X] EUR | [X] | [X] | [X]% | [X] EUR | [X] | [X]x |

Benchmarks : CTR > 3% | CPC < 3 EUR | Conv. rate > 2%

--- 4. META ADS DETAIL ---

| Campagne | Dépense | Impressions | Reach | CTR | CPC | CPM | Conv. | ROAS |
|----------|---------|------------|-------|-----|-----|-----|-------|------|
| [camp 1] | [X] EUR | [X] | [X] | [X]% | [X] EUR | [X] EUR | [X] | [X]x |

Fréquence moyenne : [X] [alerte si > 3]
Benchmarks : CTR > 1% | CPC < 2 EUR | CPM < 15 EUR

--- 5. PIPELINE LEADS ---

| Étape | Nombre | Taux passage |
|-------|--------|-------------|
| Nouveau | [X] | - |
| Contacté | [X] | [X]% |
| Repondu | [X] | [X]% |
| RDV | [X] | [X]% |
| Client | [X] | [X]% |
| Perdu | [X] | [X]% |

Temps moyen de conversion : ~[X] jours
Taux de conversion global : [X]%

--- 6. PRODUCTION CREATIVE ---

Visuels générés : [X]
Visuels valides : [X] ([X]%)
Coût génération : $[X]
Contenus publies : [X]

--- 7. EMAIL ---

Emails envoyés : [X]
Taux d'ouverture : [X]%
Taux de clic : [X]%
Réponses : [X]

--- 8. RECOMMANDATIONS ---

PRIORITE HAUTE :
1. [Action prioritaire basée sur les donnees]

PRIORITE MOYENNE :
2. [Action secondaire]
3. [Action tertiaire]

PRIORITE BASSE :
4. [Optimisation a faire quand le temps le permet]

--- 9. OBJECTIFS PROCHAINE PERIODE ---

| Métrique | Actuel | Objectif |
|----------|--------|----------|
| Coût/lead | [X] EUR | [X] EUR (-[X]%) |
| ROAS | [X]x | [X]x |
| Leads/semaine | [X] | [X] |
| Taux conversion | [X]% | [X]% |

===================================="
```

### Étape 4 : Sauvegarder

```
1. Logger dans Airtable (table Campagnes Ads) : mettre a jour les métriques

2. Sauvegarder les apprentissages clés dans memory/knowledge/lessons.md :
   "## Rapport [date]
   - Meilleur canal : [canal]
   - Apprentissage clé : [insight]"

3. Proposer :
   "Rapport généré !

   Tu veux :
   a) Optimiser Google Ads -> /google-optimize
   b) Tester de nouvelles créatives Meta -> /meta-creative-test
   c) Contacter les leads non traites -> /icebreaker
   d) Planifier du contenu -> /content-plan
   e) Sauvegarder les apprentissages -> /memory-save"
```

## Règles

- TOUJOURS collecter TOUTES les sources disponibles (ne pas ignorer un canal)
- TOUJOURS comparer aux benchmarks pour contextualiser
- TOUJOURS proposer des recommandations actionnables
- TOUJOURS identifier le meilleur ET le pire canal
- Si un canal n'est pas configure, l'indiquer clairement
- Les coûts Google Ads en micros (diviser par 1 000 000)
- Les montants Meta en centimes (diviser par 100)
- NE PAS générer un rapport sans au moins 7 jours de donnees
- TOUJOURS sauvegarder les insights clés dans lessons.md
