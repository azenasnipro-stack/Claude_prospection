---
description: Tableau de bord unifié. Vue d'ensemble des leads, campagnes Google/Meta, visuels, contenu. Métriques clés en un coup d'oeil.
---
# Dashboard - Tableau de bord unifié

Vue d'ensemble de toutes les métriques marketing en un coup d'oeil.

## Quand activer

- L'utilisateur tape `/dashboard`
- L'utilisateur veut voir ses stats globales

## Prérequis

```
1. Lire memory/operational/config.md -> Base ID Airtable, Table IDs
2. Lire memory/operational/ads-config.md -> Google Ads + Meta Ads config
3. Au moins une source de données configurée (Airtable, Google Ads, ou Meta Ads)
```

## Workflow

### Étape 1 : Collecte des données

Récupérer en parallèle :

```
1. CONTACTS (Airtable) :
   mcp__airtable__list_records(baseId, tableContactsId)
   -> Compter par statut : Nouveau, Contacté, Répondu, RDV, Client, Perdu

2. CAMPAGNES ADS (Airtable) :
   mcp__airtable__list_records(baseId, tableCampagnesId)
   -> Campagnes actives, dépense totale, ROAS moyen

3. VISUELS (Airtable) :
   mcp__airtable__list_records(baseId, tableVisuelsId)
   -> Total, validés, rejetés, coût total

4. CONTENU (Airtable) :
   mcp__airtable__list_records(baseId, tableContenuId)
   -> Publiés, brouillons, planifiés

5. GOOGLE ADS (si configuré) :
   mcp__google-ads__get_campaign_performance(date_range="LAST_7_DAYS")
   -> Dépense, clics, conversions, ROAS

6. META ADS (si configuré) :
   mcp__meta-ads__get_account_insights(date_preset="last_7d")
   -> Dépense, impressions, clics, conversions, ROAS
```

### Étape 2 : Affichage du dashboard

```
"=== DASHBOARD CLAUDE GROWTH OS ===
Date : [date] | Période : 7 derniers jours

--- PIPELINE LEADS ---
| Statut | Nombre | % |
|--------|--------|---|
| Nouveau | [X] | [X]% |
| Contacté | [X] | [X]% |
| Répondu | [X] | [X]% |
| RDV | [X] | [X]% |
| Client | [X] | [X]% |
| Perdu | [X] | [X]% |
| TOTAL | [X] | 100% |

Taux de conversion global : [X]% (Nouveau → Client)

--- PUBLICITES ---

GOOGLE ADS (7 jours) :
| Métrique | Valeur |
|----------|--------|
| Dépense | [X] EUR |
| Clics | [X] |
| Conversions | [X] |
| CPC moyen | [X] EUR |
| ROAS | [X]x |

META ADS (7 jours) :
| Métrique | Valeur |
|----------|--------|
| Dépense | [X] EUR |
| Impressions | [X] |
| Clics | [X] |
| Conversions | [X] |
| CPM | [X] EUR |
| ROAS | [X]x |

DÉPENSE TOTALE ADS : [X] EUR | ROAS COMBINE : [X]x

--- VISUELS ---
| Total | Validés | Rejetés | Coût total |
|-------|---------|---------|------------|
| [X] | [X] | [X] | $[X] |

--- CONTENU ---
| Publiés | Brouillons | Planifiés |
|---------|------------|-----------|
| [X] | [X] | [X] |

--- ALERTES ---
[Si fréquence Meta > 3] : Fatigue publicitaire détectée
[Si ROAS < 1] : Campagne non rentable
[Si leads Nouveau > 20] : Leads non traités à contacter
[Si aucun contenu planifié] : Pipeline contenu vide
"
```

### Étape 3 : Actions suggérées

```
"Actions recommandées :

[Si leads non traités] -> '/icebreaker' pour contacter les nouveaux leads
[Si ROAS bas] -> '/google-optimize' ou '/meta-creative-test' pour améliorer
[Si visuels rejetés > 50%] -> '/brief' pour revoir le brief créatif
[Si contenu vide] -> '/content-plan' pour planifier du contenu

Analyse plus détaillée ?
a) /google-perf - Détails Google Ads
b) /meta-perf - Détails Meta Ads
c) /crm - Gérer les leads
d) /report - Rapport complet cross-canal
e) /weekly - Revue hebdomadaire"
```

## Règles

- TOUJOURS récupérer les données en parallèle pour la vitesse
- TOUJOURS afficher les alertes si des seuils sont dépassés
- Si un canal n'est pas configuré, l'indiquer (ex: "Google Ads : non configuré")
- NE PAS faire d'appels API détaillés (c'est le rôle de /google-perf et /meta-perf)
- TOUJOURS proposer des actions concrètes basées sur les métriques
- Les coûts Google Ads sont en micros (diviser par 1 000 000)
- Les montants Meta Ads sont en centimes (diviser par 100)
