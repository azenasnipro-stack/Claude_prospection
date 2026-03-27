---
name: google-campaign
description: Creer ou modifier une campagne Google Ads Search. Structure, groupes d'annonces, mots-cles, encheres, budget.
trigger_keywords:
  - google campaign
  - campagne google
  - creer campagne google
  - google ads campagne
  - lancer google ads
related_skills:
  - google-ads-setup
  - google-keywords
  - ad-copy
  - google-perf
  - google-optimize
---

# Google Campaign

Creer ou modifier une campagne Google Ads.

## Quand activer

- L'utilisateur tape `/google-campaign`
- L'utilisateur veut creer ou modifier une campagne Google Ads

## Pre-requis

```
1. Verifier Google Ads connecte : mcp__google-ads__list_accounts()
   Si erreur -> "Google Ads n'est pas connecte. Lance /google-ads-setup d'abord."

2. Lire memory/operational/ads-config.md -> Customer ID
3. Lire memory/identity/offer.md -> offre, prix
4. Lire memory/identity/icp.md -> audience
```

## Workflow

### Etape 1 : Objectif de la campagne

```
"On va creer ta campagne Google Ads. Quelques questions :

Question 1 : Quel est l'objectif ?
a) Generer des leads (formulaires, appels, demos)
b) Vendre un produit/service (e-commerce, page de vente)
c) Trafic vers le site web
d) Notoriete de marque

Question 2 : Quel budget quotidien ?
(Recommande pour demarrer : 10-30 EUR/jour)

Question 3 : Quelle zone geographique ?
(Pays, regions, villes specifiques)

Question 4 : URL de destination (landing page) ?"
```

### Etape 2 : Structure de la campagne

```
"Voici la structure que je te propose :

CAMPAGNE : [Nom base sur l'offre]
- Type : Search
- Budget : [X] EUR/jour
- Zone : [geographie]
- Strategie d'encheres : Maximize Conversions (si tracking installe)
                         ou Maximize Clicks (pour commencer)

GROUPE D'ANNONCES 1 : [Theme principal]
- Mots-cles : [5-10 mots-cles]
- Match type : Phrase match (equilibre volume/precision)

GROUPE D'ANNONCES 2 : [Theme secondaire] (optionnel)
- Mots-cles : [5-10 mots-cles]

ANNONCES : 3 variantes par groupe (pour A/B test)

Ca te convient ? Tu veux modifier la structure ?"
```

### Etape 3 : Mots-cles

Si pas de keywords, proposer `/google-keywords` d'abord.

Sinon, structurer les mots-cles :

```
MOTS-CLES DU GROUPE 1 :
| Mot-cle | Match type | Volume estime | Concurrence |
|---------|-----------|--------------|-------------|
| "mot-cle 1" | Phrase | Eleve | Moyenne |
| "mot-cle 2" | Phrase | Moyen | Faible |
...

MOTS-CLES NEGATIFS (a exclure) :
- gratuit
- emploi
- formation
- [mots-cles non pertinents]
```

### Etape 4 : Annonces

Utiliser les textes de `/ad-copy` si disponibles, sinon generer :

```
ANNONCE 1 (Benefice direct) :
H1: [30 car.] | H2: [30 car.] | H3: [30 car.]
D1: [90 car.]
D2: [90 car.]

ANNONCE 2 (Probleme-solution) :
H1: [30 car.] | H2: [30 car.] | H3: [30 car.]
D1: [90 car.]
D2: [90 car.]

ANNONCE 3 (Social proof) :
H1: [30 car.] | H2: [30 car.] | H3: [30 car.]
D1: [90 car.]
D2: [90 car.]
```

### Etape 5 : Resume et validation

```
"Voici le resume complet de ta campagne :

CAMPAGNE : [nom]
- Budget : [X] EUR/jour ([X] EUR/mois estime)
- Zone : [geographie]
- Encheres : [strategie]
- Groupes : [nombre]
- Mots-cles : [nombre total]
- Annonces : [nombre]
- URL : [landing page]

COUT ESTIME :
- Budget mensuel : ~[X] EUR
- CPC moyen estime : [X] EUR
- Clics estimes/mois : ~[X]

Tu confirmes la creation ?"
```

### Etape 6 : Creer via GAQL

Utiliser `mcp__google-ads__execute_gaql_query` pour creer les elements.

Note : la creation de campagnes via GAQL est complexe. Si le MCP ne supporte pas la creation directe, fournir les instructions pour creer manuellement dans l'interface Google Ads avec tous les parametres prepares.

### Etape 7 : Logger dans Airtable

```
mcp__airtable__create_record(
  baseId, tableId=campagnes_table_id,
  fields: {
    "Nom": nom_campagne,
    "Plateforme": "Google Ads",
    "Statut": "Active",
    "Budget": budget_mensuel,
    "Date debut": date_du_jour,
    "Notes": resume_complet
  }
)
```

### Etape 8 : Suite

```
"Campagne creee !

Les premieres 48h sont une periode d'apprentissage.
Ne touche a rien pendant 3-5 jours pour laisser Google optimiser.

Prochaines etapes :
- /google-perf : verifier les performances dans 3-5 jours
- /google-optimize : obtenir des recommandations d'optimisation
- /report : rapport complet de la campagne"
```

## Regles

- TOUJOURS afficher le budget MENSUEL estime (pas juste quotidien)
- TOUJOURS inclure des mots-cles negatifs
- TOUJOURS creer minimum 3 annonces par groupe (A/B test)
- TOUJOURS rappeler la periode d'apprentissage (3-5 jours)
- Les couts sont en micros dans l'API (diviser par 1 000 000)
- NE PAS toucher a une campagne dans les 48h suivant le lancement
- TOUJOURS logger la campagne dans Airtable
