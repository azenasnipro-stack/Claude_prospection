---
name: report
description: Rapport detaille cross-canal. LinkedIn + Google Ads + Meta Ads + Email. Analyse approfondie, tendances, recommandations strategiques.
trigger_keywords:
  - report
  - rapport
  - rapport campagne
  - rapport mensuel
  - bilan
  - resultats globaux
related_skills:
  - dashboard
  - weekly
  - google-perf
  - meta-perf
  - crm
---

# Campaign Report - Rapport cross-canal

Rapport detaille combinant toutes les sources : LinkedIn, Google Ads, Meta Ads, Email, CRM.

## Quand activer

- L'utilisateur tape `/report`
- L'utilisateur veut un rapport detaille de ses campagnes

## Pre-requis

```
1. Lire memory/operational/config.md -> Base ID Airtable, Table IDs
2. Lire memory/operational/ads-config.md -> Config ads
3. Au moins 2 semaines de donnees pour un rapport significatif
```

## Workflow

### Etape 1 : Periode

```
"On va generer un rapport cross-canal.

Quelle periode ?
a) 7 derniers jours
b) 14 derniers jours
c) 30 derniers jours (recommande)
d) Ce mois-ci
e) Mois dernier
f) Personnalise (donne-moi les dates)"
```

### Etape 2 : Collecte exhaustive

Recuperer en parallele toutes les donnees :

```
1. CRM / LEADS :
   mcp__airtable__list_records(baseId, tableLeadsId)
   - Leads par source (LinkedIn, Google, Meta, Email, Referral)
   - Leads par statut
   - Nouveaux leads sur la periode
   - Conversions (Nouveau → Client) sur la periode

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

4. EMAIL (Resend) :
   mcp__resend__list-emails() -> emails envoyes, ouverts, cliques

5. VISUELS :
   mcp__airtable__list_records(baseId, tableVisuelsId)
   - Visuels generes sur la periode, cout total

6. CONTENU :
   mcp__airtable__list_records(baseId, tableContenuId)
   - Contenus publies sur la periode
```

### Etape 3 : Rapport

```
"====================================
   RAPPORT MARKETING CROSS-CANAL
   Periode : [dates]
====================================

--- 1. RESUME EXECUTIF ---

Depense totale : [X] EUR
Leads generes : [X]
Cout par lead moyen : [X] EUR
Clients gagnes : [X]
ROAS global : [X]x

TENDANCE : [En hausse / Stable / En baisse] vs periode precedente

--- 2. ACQUISITION PAR CANAL ---

| Canal | Depense | Leads | Cout/Lead | Clients | ROAS |
|-------|---------|-------|-----------|---------|------|
| Google Ads | [X] EUR | [X] | [X] EUR | [X] | [X]x |
| Meta Ads | [X] EUR | [X] | [X] EUR | [X] | [X]x |
| LinkedIn (organique) | 0 EUR | [X] | 0 EUR | [X] | - |
| Email | [X] EUR | [X] | [X] EUR | [X] | [X]x |
| Referral | 0 EUR | [X] | 0 EUR | [X] | - |
| TOTAL | [X] EUR | [X] | [X] EUR | [X] | [X]x |

MEILLEUR CANAL : [canal] (meilleur ROAS ou cout/lead)
A AMELIORER : [canal] (pire performance)

--- 3. GOOGLE ADS DETAIL ---

| Campagne | Depense | Impressions | Clics | CTR | CPC | Conv. | ROAS |
|----------|---------|------------|-------|-----|-----|-------|------|
| [camp 1] | [X] EUR | [X] | [X] | [X]% | [X] EUR | [X] | [X]x |

Benchmarks : CTR > 3% | CPC < 3 EUR | Conv. rate > 2%

--- 4. META ADS DETAIL ---

| Campagne | Depense | Impressions | Reach | CTR | CPC | CPM | Conv. | ROAS |
|----------|---------|------------|-------|-----|-----|-----|-------|------|
| [camp 1] | [X] EUR | [X] | [X] | [X]% | [X] EUR | [X] EUR | [X] | [X]x |

Frequence moyenne : [X] [alerte si > 3]
Benchmarks : CTR > 1% | CPC < 2 EUR | CPM < 15 EUR

--- 5. PIPELINE LEADS ---

| Etape | Nombre | Taux passage |
|-------|--------|-------------|
| Nouveau | [X] | - |
| Contacte | [X] | [X]% |
| Interesse | [X] | [X]% |
| Qualifie | [X] | [X]% |
| Client | [X] | [X]% |
| Perdu | [X] | [X]% |

Temps moyen de conversion : ~[X] jours
Taux de conversion global : [X]%

--- 6. PRODUCTION CREATIVE ---

Visuels generes : [X]
Visuels valides : [X] ([X]%)
Cout generation : $[X]
Contenus publies : [X]

--- 7. EMAIL ---

Emails envoyes : [X]
Taux d'ouverture : [X]%
Taux de clic : [X]%
Reponses : [X]

--- 8. RECOMMANDATIONS ---

PRIORITE HAUTE :
1. [Action prioritaire basee sur les donnees]

PRIORITE MOYENNE :
2. [Action secondaire]
3. [Action tertiaire]

PRIORITE BASSE :
4. [Optimisation a faire quand le temps le permet]

--- 9. OBJECTIFS PROCHAINE PERIODE ---

| Metrique | Actuel | Objectif |
|----------|--------|----------|
| Cout/lead | [X] EUR | [X] EUR (-[X]%) |
| ROAS | [X]x | [X]x |
| Leads/semaine | [X] | [X] |
| Taux conversion | [X]% | [X]% |

===================================="
```

### Etape 4 : Sauvegarder

```
1. Logger dans Airtable (table Campagnes Ads) : mettre a jour les metriques

2. Sauvegarder les apprentissages cles dans memory/knowledge/lessons.md :
   "## Rapport [date]
   - Meilleur canal : [canal]
   - Apprentissage cle : [insight]"

3. Proposer :
   "Rapport genere !

   Tu veux :
   a) Optimiser Google Ads -> /google-optimize
   b) Tester de nouvelles creatives Meta -> /meta-creative-test
   c) Contacter les leads non traites -> /icebreaker
   d) Planifier du contenu -> /content-plan
   e) Sauvegarder les apprentissages -> /memory-save"
```

## Regles

- TOUJOURS collecter TOUTES les sources disponibles (ne pas ignorer un canal)
- TOUJOURS comparer aux benchmarks pour contextualiser
- TOUJOURS proposer des recommandations actionnables
- TOUJOURS identifier le meilleur ET le pire canal
- Si un canal n'est pas configure, l'indiquer clairement
- Les couts Google Ads en micros (diviser par 1 000 000)
- Les montants Meta en centimes (diviser par 100)
- NE PAS generer un rapport sans au moins 7 jours de donnees
- TOUJOURS sauvegarder les insights cles dans lessons.md
