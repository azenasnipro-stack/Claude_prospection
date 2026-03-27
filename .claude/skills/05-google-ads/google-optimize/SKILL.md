---
name: google-optimize
description: Recommandations d'optimisation Google Ads. Encheres, budgets, mots-cles negatifs, qualite des annonces, structure.
trigger_keywords:
  - google optimize
  - optimiser google
  - ameliorer google ads
  - optimisation campagne
  - google recommandations
related_skills:
  - google-perf
  - google-campaign
  - google-keywords
  - ad-copy
---

# Google Optimize - Optimisation Google Ads

Recommandations d'optimisation basees sur les donnees de performance.

## Quand activer

- L'utilisateur tape `/google-optimize`
- L'utilisateur demande comment ameliorer ses campagnes Google Ads

## Pre-requis

```
1. Verifier Google Ads connecte : mcp__google-ads__list_accounts()
   Si erreur -> "Google Ads n'est pas connecte. Lance /google-ads-setup d'abord."

2. Lire memory/operational/ads-config.md -> Customer ID
3. Idealement, /google-perf a ete lance recemment (donnees fraiches)
```

## Workflow

### Etape 1 : Collecter les donnees

Lancer les requetes GAQL pour analyser les 30 derniers jours :

```
REQUETE 1 - Performances campagnes :
SELECT
  campaign.name, campaign.status, campaign.bidding_strategy_type,
  campaign_budget.amount_micros,
  metrics.impressions, metrics.clicks, metrics.ctr,
  metrics.average_cpc, metrics.cost_micros,
  metrics.conversions, metrics.cost_per_conversion,
  metrics.search_impression_share
FROM campaign
WHERE campaign.status = 'ENABLED'
AND segments.date DURING LAST_30_DAYS

REQUETE 2 - Mots-cles :
SELECT
  ad_group_criterion.keyword.text,
  ad_group_criterion.keyword.match_type,
  ad_group_criterion.quality_info.quality_score,
  metrics.impressions, metrics.clicks, metrics.ctr,
  metrics.average_cpc, metrics.cost_micros, metrics.conversions
FROM keyword_view
WHERE segments.date DURING LAST_30_DAYS
AND metrics.impressions > 0
ORDER BY metrics.cost_micros DESC
LIMIT 50

REQUETE 3 - Termes de recherche (ce que les gens tapent vraiment) :
SELECT
  search_term_view.search_term,
  metrics.impressions, metrics.clicks,
  metrics.cost_micros, metrics.conversions
FROM search_term_view
WHERE segments.date DURING LAST_30_DAYS
AND metrics.impressions > 10
ORDER BY metrics.cost_micros DESC
LIMIT 30

REQUETE 4 - Annonces :
SELECT
  ad_group_ad.ad.responsive_search_ad.headlines,
  ad_group_ad.ad.responsive_search_ad.descriptions,
  metrics.impressions, metrics.clicks, metrics.ctr,
  metrics.conversions
FROM ad_group_ad
WHERE ad_group_ad.status = 'ENABLED'
AND segments.date DURING LAST_30_DAYS
ORDER BY metrics.impressions DESC
LIMIT 20
```

### Etape 2 : Analyser et diagnostiquer

Pour chaque campagne, evaluer :

```
GRILLE DE DIAGNOSTIC :

1. CTR (Click-Through Rate)
   - > 5% : Excellent
   - 3-5% : Bon
   - 2-3% : Moyen -> ameliorer les annonces
   - < 2% : Faible -> revoir mots-cles ET annonces

2. Quality Score (mots-cles)
   - 8-10 : Excellent
   - 6-7 : Bon
   - 4-5 : Moyen -> ameliorer la pertinence
   - 1-3 : Faible -> restructurer le groupe d'annonces

3. Search Impression Share
   - > 80% : Bonne couverture
   - 50-80% : Marge de croissance -> augmenter budget ou encheres
   - < 50% : Sous-exploite -> revoir la strategie

4. Cout par conversion
   - < prix de l'offre / 3 : Rentable
   - prix / 3 a prix / 2 : Correct
   - > prix / 2 : Trop cher -> optimiser

5. Taux de conversion
   - > 5% : Excellent
   - 2-5% : Normal
   - < 2% : Landing page a ameliorer
```

### Etape 3 : Generer les recommandations

```
"=== RECOMMANDATIONS D'OPTIMISATION ===

Basees sur les 30 derniers jours de donnees.

--- PRIORITE HAUTE (faire cette semaine) ---

1. MOTS-CLES NEGATIFS A AJOUTER :
   Ces termes de recherche generent du cout sans conversion :
   - "[terme 1]" -> [X] EUR depenses, 0 conversion
   - "[terme 2]" -> [X] EUR depenses, 0 conversion
   - "[terme 3]" -> [X] EUR depenses, 0 conversion
   Economies estimees : [X] EUR/mois

2. MOTS-CLES A PAUSER :
   Quality Score < 4 et pas de conversion :
   - "[mot-cle]" (QS: [X], cout: [X] EUR, 0 conv.)
   - "[mot-cle]" (QS: [X], cout: [X] EUR, 0 conv.)

3. BUDGET A REEQUILIBRER :
   - [Campagne A] : augmenter de [X] EUR/jour (meilleur ROAS)
   - [Campagne B] : reduire de [X] EUR/jour (ROAS faible)

--- PRIORITE MOYENNE (faire sous 2 semaines) ---

4. ANNONCES A AMELIORER :
   - Groupe "[nom]" : CTR [X]% (sous benchmark)
   - Suggestion : ajouter une variante avec [benefice/CTA different]
   -> Lance /ad-copy pour generer de nouvelles variantes

5. MOTS-CLES A AJOUTER :
   Termes de recherche performants pas encore cibles :
   - "[terme]" -> [X] clics, [X] conversions, [X]% CTR
   - "[terme]" -> [X] clics, [X] conversions, [X]% CTR
   -> Lance /google-keywords pour les ajouter

6. MATCH TYPE A AJUSTER :
   - "[mot-cle]" : passer de Broad a Phrase (trop de bruit)
   - "[mot-cle]" : passer de Exact a Phrase (volume insuffisant)

--- PRIORITE BASSE (optimisation continue) ---

7. STRUCTURE :
   - [Suggestion de restructuration si groupes trop larges]

8. ENCHERES :
   - [Ajustements d'encheres par appareil, heure, ou zone geo]

9. EXTENSIONS :
   - Ajouter des sitelinks si pas encore fait
   - Ajouter des extensions d'appel si applicable"
```

### Etape 4 : Plan d'action

```
"=== PLAN D'ACTION ===

CETTE SEMAINE :
[ ] Ajouter [X] mots-cles negatifs
[ ] Pauser [X] mots-cles non performants
[ ] Reequilibrer le budget entre campagnes

SEMAINE PROCHAINE :
[ ] Creer [X] nouvelles variantes d'annonces
[ ] Ajouter [X] nouveaux mots-cles performants
[ ] Ajuster les match types

DANS 2 SEMAINES :
[ ] Verifier l'impact des changements avec /google-perf
[ ] Ajuster les encheres selon les resultats

ECONOMIES ESTIMEES : [X] EUR/mois
AMELIORATION ESTIMEE : +[X]% conversions

Tu veux que j'applique certaines de ces recommandations ?
a) Ajouter les mots-cles negatifs maintenant
b) Generer de nouvelles annonces (/ad-copy)
c) Rechercher de nouveaux mots-cles (/google-keywords)
d) Tout voir en detail pour une recommandation specifique"
```

### Etape 5 : Appliquer (si valide)

Si l'utilisateur valide des actions :

**Mots-cles negatifs :**
```
Requete GAQL pour ajouter des mots-cles negatifs au niveau campagne.
Note : si le MCP ne supporte pas la mutation, fournir les instructions
pour les ajouter manuellement dans l'interface Google Ads.
```

**Logger les optimisations :**
```
Mettre a jour memory/operational/campaigns-log.md :

## Optimisation [date]
- Campagne : [nom]
- Actions : [liste des actions effectuees]
- Raison : [basee sur les donnees]
- Impact attendu : [estimation]
```

### Etape 6 : Suite

```
"Optimisations planifiees !

Rappel : apres chaque changement, attends 3-5 jours avant de re-analyser.
Google a besoin de temps pour s'adapter.

Prochaines etapes :
- /google-perf : re-analyser dans 5-7 jours
- /ad-copy : generer de nouvelles variantes d'annonces
- /google-keywords : trouver de nouveaux mots-cles
- /report : rapport complet cross-canal"
```

## Regles

- TOUJOURS baser les recommandations sur les DONNEES (pas des intuitions)
- TOUJOURS chiffrer l'impact estime (economies, gain de conversions)
- TOUJOURS prioriser les recommandations (haute/moyenne/basse)
- TOUJOURS proposer un plan d'action avec timeline
- NE PAS recommander de changer une campagne lancee depuis moins de 7 jours
- NE PAS recommander trop de changements a la fois (max 3-5 par semaine)
- TOUJOURS rappeler le delai de 3-5 jours entre les changements
- TOUJOURS logger les optimisations dans campaigns-log.md
- Les mots-cles negatifs sont le levier d'optimisation le plus rapide
- Diviser cost_micros par 1 000 000 pour les montants en EUR
