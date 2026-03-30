---
description: Créer ou modifier une campagne Meta Ads (Facebook/Instagram). Objectif, budget, placement, planning, structure complete.
---
# Meta Campaign

Créer ou modifier une campagne Meta Ads (Facebook/Instagram).

## Quand activer

- L'utilisateur tape `/meta-campaign`
- L'utilisateur veut créer ou modifier une campagne Facebook/Instagram

## Prérequis

```
1. Vérifier Meta Ads connecté
   Si erreur -> "Meta Ads n'est pas connecté. Lance /meta-ads-setup d'abord."

2. Lire memory/operational/ads-config.md -> Ad Account ID
3. Lire memory/identity/offer.md -> offre, prix
4. Lire memory/identity/persona.md (section Client Ideal) -> audience cible
5. Lire memory/identity/brand.md -> identité visuelle
```

## Workflow

### Étape 1 : Objectif de la campagne

```
"On va créer ta campagne Meta Ads. Quelques questions :

Question 1 : Quel est l'objectif ?
a) LEADS - Générer des leads (formulaires, appels)
b) SALES - Vendre un produit/service (e-commerce)
c) TRAFFIC - Envoyer du trafic vers ton site
d) AWARENESS - Faire connaitre ta marque
e) ENGAGEMENT - Booster l'engagement (likes, commentaires)
f) APP_PROMOTION - Promouvoir une app

Question 2 : Quel budget quotidien ?
(Recommandé pour démarrer : 10-20 EUR/jour)

Question 3 : Durée de la campagne ?
a) Continue (pas de date de fin)
b) 7 jours (test rapide)
c) 14 jours (recommandé pour un premier test)
d) 30 jours
e) Personnalise

Question 4 : Ou diffuser ?
a) Facebook + Instagram (recommandé)
b) Facebook uniquement
c) Instagram uniquement
d) Audience Network aussi"
```

### Étape 2 : Structure de la campagne

```
"Voici la structure que je te propose :

CAMPAGNE : [Nom base sur l'offre]
- Objectif : [objectif choisi]
- Budget : [X] EUR/jour ([X] EUR/mois estime)
- Durée : [dates]
- Optimisation : [selon objectif]

AD SET 1 : [Audience principale]
- Audience : [description - voir /meta-targeting]
- Placements : [automatiques ou spécifiques]
- Age : [tranche d'age]
- Localisation : [zone geo]

AD SET 2 : [Audience test] (optionnel)
- Audience lookalike ou intérêts différents
- Même budget pour A/B test

ANNONCES : 3-5 variantes par ad set
- Mix de formats (image, carousel, video)

Ça te convient ? Tu veux modifier quelque chose ?"
```

### Étape 3 : Audiences

Si pas d'audience définie, proposer `/meta-targeting`.

Sinon, utiliser les audiences existantes :

```
AUDIENCE DE L'AD SET 1 :
- Type : [Custom / Lookalike / Interests]
- Taille estimee : [X] personnes
- Localisation : [zone]
- Age : [min]-[max]
- Genre : [Tous / Homme / Femme]
- Interets : [liste]
- Exclusions : [liste]
```

### Étape 4 : Creatives (annonces)

Vérifier si des visuels existent dans `generated/` ou Airtable table Visuels.
Vérifier si des textes existent via `/ad-copy`.

Si rien n'existe :

```
"Tu n'as pas encore de visuels ni de textes pub.

Je te recommandé :
1. /brief : définir ton identité visuelle
2. /ad-copy : écrire les textes (primary text, headline, description)
3. /visuel : générer les visuels publicitaires

Ou je peux générer les textes maintenant et tu ajouteras les visuels apres.
Que preferes-tu ?"
```

Si les textes/visuels existent :

```
ANNONCE 1 (Image - Bénéfice direct) :
- Visuel : [nom du visuel ou description]
- Primary text : "[texte]" (125 car.)
- Headline : "[titre]" (40 car.)
- Description : "[description]" (30 car.)
- CTA : [Learn More / Sign Up / Get Offer / Book Now / Shop Now]
- URL : [landing page]

ANNONCE 2 (Carousel - Étapes/Benefices) :
- Cards : [3-5 images]
- Primary text : "[texte commun]"
- Card headlines : "[titre 1]", "[titre 2]", "[titre 3]"
- CTA : [...]

ANNONCE 3 (Image - Social proof) :
- Visuel : [avec témoignage ou chiffre]
- Primary text : "[texte avec preuve sociale]"
- Headline : "[proposition de valeur]"
- CTA : [...]
```

### Étape 5 : Résumé et validation

```
"Voici le résumé complet de ta campagne :

CAMPAGNE : [nom]
- Objectif : [objectif]
- Budget : [X] EUR/jour ([X] EUR/mois estime)
- Durée : [dates ou continue]
- Placements : [Facebook + Instagram / ...]

AD SET 1 : [nom audience]
- Audience : [description resumee]
- Taille : ~[X] personnes

ANNONCES : [nombre] variantes
- Formats : [image, carousel, ...]

COUT ESTIME :
- Budget mensuel : ~[X] EUR
- CPM estime : 5-15 EUR (selon audience)
- Clics estimes/mois : ~[X]
- Coût/clic estime : [X] EUR

Tu confirmes la création ?"
```

### Étape 6 : Créer via le MCP Meta Ads

```
1. Créer la campagne :
   mcp__meta-ads__create_campaign(
     ad_account_id, name, objective, status="PAUSED",
     special_ad_categories=[]
   )

2. Créer l'ad set :
   mcp__meta-ads__create_adset(
     ad_account_id, campaign_id, name,
     daily_budget (en centimes!), billing_event,
     optimization_goal, targeting, start_time
   )

3. Créer les annonces :
   Pour chaque variante :
   mcp__meta-ads__create_ad_creative(...)
   mcp__meta-ads__create_ad(ad_set_id, creative_id, name, status)

Note : les budgets sont en CENTIMES (10 EUR = 1000)
```

### Étape 7 : Logger dans Airtable

```
mcp__airtable__create_record(
  baseId, tableId=campagnes_table_id,
  fields: {
    "Nom": nom_campagne,
    "Plateforme": "Meta Ads",
    "Statut": "Active",
    "Budget": budget_mensuel,
    "Date debut": date_du_jour,
    "Notes": resume_complet
  }
)
```

### Étape 8 : Activer et suite

```
"Campagne créée en mode PAUSE.

Pour l'activer :
a) Activer maintenant
b) Garder en pause (je verifierai les visuels d'abord)

IMPORTANT :
- Les premières 24-48h sont la 'learning phase' de Meta
- Ne touche a RIEN pendant 3-5 jours
- Meta a besoin de ~50 conversions pour optimiser

Prochaines étapes :
- /meta-perf : vérifier les performances dans 3-5 jours
- /meta-creative-test : tester différentes créatives
- /report : rapport complet de la campagne"
```

## Règles

- TOUJOURS afficher le budget MENSUEL estime
- TOUJOURS créer en mode PAUSE d'abord (l'utilisateur active manuellement)
- TOUJOURS créer minimum 3 variantes d'annonces
- TOUJOURS rappeler la learning phase (3-5 jours, ~50 conversions)
- Les budgets sont en CENTIMES dans l'API (multiplier par 100)
- TOUJOURS logger la campagne dans Airtable
- TOUJOURS vérifier que les visuels existent avant de créer les annonces
- NE PAS toucher a une campagne dans les 48h suivant le lancement
- TOUJOURS proposer de créer les visuels/textes si manquants
