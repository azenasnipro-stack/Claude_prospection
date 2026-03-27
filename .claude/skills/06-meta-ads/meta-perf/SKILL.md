---
name: meta-perf
description: Analyser les performances des campagnes Meta Ads. CPM, CPC, CTR, ROAS, frequence, breakdown par audience et creative.
trigger_keywords:
  - meta perf
  - performance meta
  - performance facebook
  - resultats meta
  - stats facebook
  - stats instagram
  - metriques meta
related_skills:
  - meta-campaign
  - meta-creative-test
  - meta-targeting
  - dashboard
  - report
---

# Meta Performance - Analyse Meta Ads

Analyser les performances des campagnes Meta Ads (Facebook/Instagram).

## Quand activer

- L'utilisateur tape `/meta-perf`
- L'utilisateur demande les performances de ses campagnes Meta

## Pre-requis

```
1. Verifier Meta Ads connecte
   Si erreur -> "Meta Ads n'est pas connecte. Lance /meta-ads-setup d'abord."

2. Lire memory/operational/ads-config.md -> Ad Account ID
3. Lire memory/operational/campaigns-log.md -> campagnes actives
```

## Workflow

### Etape 1 : Periode d'analyse

```
"On va analyser tes performances Meta Ads.

Quelle periode ?
a) 7 derniers jours
b) 14 derniers jours (recommande)
c) 30 derniers jours
d) Ce mois-ci
e) Mois dernier
f) Personnalise (donne-moi les dates)"
```

### Etape 2 : Vue d'ensemble du compte

```
mcp__meta-ads__get_account_insights(
  ad_account_id,
  date_preset ou time_range,
  fields: ["impressions", "clicks", "ctr", "cpc", "cpm",
           "spend", "reach", "frequency",
           "actions", "cost_per_action_type",
           "purchase_roas"]
)
```

Afficher :

```
"=== VUE D'ENSEMBLE META ADS ===
Periode : [dates]

| Metrique | Valeur |
|----------|--------|
| Depense totale | [X] EUR |
| Impressions | [X] |
| Portee (Reach) | [X] personnes |
| Frequence | [X] (fois vues par personne) |
| Clics | [X] |
| CTR | [X]% |
| CPC | [X] EUR |
| CPM | [X] EUR |
| Conversions | [X] |
| Cout/conversion | [X] EUR |
| ROAS | [X]x |

ALERTE FREQUENCE :
- Si frequence > 3 : 'Attention, ton audience voit ta pub trop souvent.
  Risque de fatigue publicitaire. Pense a rafraichir les creatives.'"
```

### Etape 3 : Performance par campagne

```
mcp__meta-ads__list_campaigns(ad_account_id, fields, filtering)

Pour chaque campagne active :
mcp__meta-ads__get_campaign_insights(campaign_id, date_preset, fields)
```

Afficher :

```
"=== PERFORMANCE PAR CAMPAGNE ===

| Campagne | Depense | Impressions | Clics | CTR | CPC | Conv. | ROAS |
|----------|---------|------------|-------|-----|-----|-------|------|
| [camp 1] | [X] EUR | [X] | [X] | [X]% | [X] EUR | [X] | [X]x |
| [camp 2] | [X] EUR | [X] | [X] | [X]% | [X] EUR | [X] | [X]x |

MEILLEURE CAMPAGNE : [nom] (meilleur ROAS ou cout/conversion)
A SURVEILLER : [nom] (frequence haute ou CTR en baisse)"
```

### Etape 4 : Performance par ad set (audience)

```
Pour chaque campagne :
mcp__meta-ads__list_adsets(campaign_id)
mcp__meta-ads__get_adset_insights(adset_id, date_preset, fields)
```

Afficher :

```
"=== PERFORMANCE PAR AUDIENCE ===

Campagne : [nom]

| Audience | Depense | Reach | CTR | CPC | Conv. | Cout/Conv. |
|----------|---------|-------|-----|-----|-------|------------|
| Lookalike 1% | [X] EUR | [X] | [X]% | [X] EUR | [X] | [X] EUR |
| Interets | [X] EUR | [X] | [X]% | [X] EUR | [X] | [X] EUR |
| Broad | [X] EUR | [X] | [X]% | [X] EUR | [X] | [X] EUR |

MEILLEURE AUDIENCE : [nom] -> Augmenter le budget
AUDIENCE A COUPER : [nom] -> ROAS insuffisant"
```

### Etape 5 : Performance par annonce (creative)

```
Pour chaque ad set :
mcp__meta-ads__list_ads(adset_id)
mcp__meta-ads__get_ad_insights(ad_id, date_preset, fields)
```

Afficher :

```
"=== PERFORMANCE PAR CREATIVE ===

Ad Set : [nom]

| Annonce | Format | Depense | CTR | CPC | Conv. | Hook rate |
|---------|--------|---------|-----|-----|-------|-----------|
| [ad 1] | Image | [X] EUR | [X]% | [X] EUR | [X] | [X]% |
| [ad 2] | Carousel | [X] EUR | [X]% | [X] EUR | [X] | [X]% |
| [ad 3] | Video | [X] EUR | [X]% | [X] EUR | [X] | [X]% |

MEILLEURE CREATIVE : [nom] (meilleur CTR + cout/conversion)
A REMPLACER : [nom] (CTR < 1% ou aucune conversion)

Note : Le 'hook rate' (video) = % de personnes qui regardent > 3 sec"
```

### Etape 6 : Diagnostic et recommandations

```
"=== DIAGNOSTIC META ADS ===

SANTE GLOBALE : [Bonne / Moyenne / A ameliorer]

POINTS FORTS :
- [Ce qui marche]

POINTS D'ATTENTION :
- [Ce qui ne marche pas]

ACTIONS RECOMMANDEES :
1. [Action prioritaire]
2. [Action secondaire]
3. [Action tertiaire]

BENCHMARKS META ADS :
| Metrique | Ton resultat | Benchmark moyen |
|----------|-------------|-----------------|
| CTR (lien) | [X]% | 1-2% |
| CPC | [X] EUR | 0.50-2 EUR |
| CPM | [X] EUR | 5-15 EUR |
| Frequence | [X] | < 3 (ideal) |
| ROAS | [X]x | > 2x (rentable) |
| Taux conv. | [X]% | 1-3% |

SIGNAUX D'ALERTE :
- Frequence > 3 : fatigue publicitaire -> rafraichir les creatives
- CPM en hausse : audience saturee -> elargir ou changer l'audience
- CTR en baisse : creative fatiguee -> tester de nouvelles variantes
- CPC > 3 EUR : ciblage trop large ou creative pas assez engageante

Tu veux optimiser ? Voici les options :
- /meta-creative-test : tester de nouvelles creatives
- /meta-targeting : ajuster les audiences
- /visuel : generer de nouveaux visuels"
```

### Etape 7 : Logger dans Airtable

Mettre a jour la table Campagnes Ads avec les metriques actuelles.

### Etape 8 : Suite

```
"Analyse terminee !

Prochaines etapes :
- /meta-creative-test : A/B tester de nouvelles creatives
- /meta-targeting : ajuster tes audiences
- /report : rapport complet cross-canal
- /dashboard : vue unifiee de toutes tes metriques
- /weekly : revue hebdomadaire complete"
```

## Regles

- TOUJOURS afficher la frequence (indicateur cle de fatigue)
- TOUJOURS comparer aux benchmarks pour contextualiser
- TOUJOURS identifier la meilleure et la pire audience
- TOUJOURS identifier la meilleure et la pire creative
- NE PAS analyser une campagne en learning phase (< 48h)
- TOUJOURS proposer des actions concretes
- Si frequence > 3, ALERTER sur la fatigue publicitaire
- Si CPM augmente de > 30%, ALERTER sur la saturation
- Mettre a jour Airtable apres chaque analyse
- Les montants de l'API sont en centimes (diviser par 100)
