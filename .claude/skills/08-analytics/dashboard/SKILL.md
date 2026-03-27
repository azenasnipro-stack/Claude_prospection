---
name: dashboard
description: Tableau de bord unifie. Vue d'ensemble des leads, campagnes Google/Meta, visuels, contenu. Metriques cles en un coup d'oeil.
trigger_keywords:
  - dashboard
  - tableau de bord
  - vue ensemble
  - metriques
  - stats globales
  - kpi
related_skills:
  - report
  - weekly
  - meta-perf
  - google-perf
  - crm
---

# Dashboard - Tableau de bord unifie

Vue d'ensemble de toutes les metriques marketing en un coup d'oeil.

## Quand activer

- L'utilisateur tape `/dashboard`
- L'utilisateur veut voir ses stats globales

## Pre-requis

```
1. Lire memory/operational/config.md -> Base ID Airtable, Table IDs
2. Lire memory/operational/ads-config.md -> Google Ads + Meta Ads config
3. Au moins une source de donnees configuree (Airtable, Google Ads, ou Meta Ads)
```

## Workflow

### Etape 1 : Collecte des donnees

Recuperer en parallele :

```
1. LEADS (Airtable) :
   mcp__airtable__list_records(baseId, tableLeadsId)
   -> Compter par statut : Nouveau, Contacte, Interesse, Qualifie, Client, Perdu

2. CAMPAGNES ADS (Airtable) :
   mcp__airtable__list_records(baseId, tableCampagnesId)
   -> Campagnes actives, depense totale, ROAS moyen

3. VISUELS (Airtable) :
   mcp__airtable__list_records(baseId, tableVisuelsId)
   -> Total, valides, rejetes, cout total

4. CONTENU (Airtable) :
   mcp__airtable__list_records(baseId, tableContenuId)
   -> Publies, brouillons, planifies

5. GOOGLE ADS (si configure) :
   mcp__google-ads__get_campaign_performance(date_range="LAST_7_DAYS")
   -> Depense, clics, conversions, ROAS

6. META ADS (si configure) :
   mcp__meta-ads__get_account_insights(date_preset="last_7d")
   -> Depense, impressions, clics, conversions, ROAS
```

### Etape 2 : Affichage du dashboard

```
"=== DASHBOARD GTM GROWTH ===
Date : [date] | Periode : 7 derniers jours

--- PIPELINE LEADS ---
| Statut | Nombre | % |
|--------|--------|---|
| Nouveau | [X] | [X]% |
| Contacte | [X] | [X]% |
| Interesse | [X] | [X]% |
| Qualifie | [X] | [X]% |
| Client | [X] | [X]% |
| Perdu | [X] | [X]% |
| TOTAL | [X] | 100% |

Taux de conversion global : [X]% (Nouveau → Client)

--- PUBLICITES ---

GOOGLE ADS (7 jours) :
| Metrique | Valeur |
|----------|--------|
| Depense | [X] EUR |
| Clics | [X] |
| Conversions | [X] |
| CPC moyen | [X] EUR |
| ROAS | [X]x |

META ADS (7 jours) :
| Metrique | Valeur |
|----------|--------|
| Depense | [X] EUR |
| Impressions | [X] |
| Clics | [X] |
| Conversions | [X] |
| CPM | [X] EUR |
| ROAS | [X]x |

DEPENSE TOTALE ADS : [X] EUR | ROAS COMBINE : [X]x

--- VISUELS ---
| Total | Valides | Rejetes | Cout total |
|-------|---------|---------|------------|
| [X] | [X] | [X] | $[X] |

--- CONTENU ---
| Publies | Brouillons | Planifies |
|---------|------------|-----------|
| [X] | [X] | [X] |

--- ALERTES ---
[Si frequence Meta > 3] : Fatigue publicitaire detectee
[Si ROAS < 1] : Campagne non rentable
[Si leads Nouveau > 20] : Leads non traites a contacter
[Si aucun contenu planifie] : Pipeline contenu vide
"
```

### Etape 3 : Actions suggerees

```
"Actions recommandees :

[Si leads non traites] -> '/icebreaker' pour contacter les nouveaux leads
[Si ROAS bas] -> '/google-optimize' ou '/meta-creative-test' pour ameliorer
[Si visuels rejetes > 50%] -> '/brief' pour revoir le brief creatif
[Si contenu vide] -> '/content-plan' pour planifier du contenu

Analyse plus detaillee ?
a) /google-perf - Details Google Ads
b) /meta-perf - Details Meta Ads
c) /crm - Gerer les leads
d) /report - Rapport complet cross-canal
e) /weekly - Revue hebdomadaire"
```

## Regles

- TOUJOURS recuperer les donnees en parallele pour la vitesse
- TOUJOURS afficher les alertes si des seuils sont depasses
- Si un canal n'est pas configure, l'indiquer (ex: "Google Ads : non configure")
- NE PAS faire d'appels API detailles (c'est le role de /google-perf et /meta-perf)
- TOUJOURS proposer des actions concretes basees sur les metriques
- Les couts Google Ads sont en micros (diviser par 1 000 000)
- Les montants Meta Ads sont en centimes (diviser par 100)
