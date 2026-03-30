---
description: Créer ou modifier une campagne Google Ads Search. Structure, groupes d'annonces, mots-clés, enchères, budget.
---
# Google Campaign

Créer ou modifier une campagne Google Ads.

## Quand activer

- L'utilisateur tape `/google-campaign`
- L'utilisateur veut créer ou modifier une campagne Google Ads

## Prérequis

```
1. Vérifier Google Ads connecté : mcp__google-ads__list_accounts()
   Si erreur -> "Google Ads n'est pas connecté. Lance /google-ads-setup d'abord."

2. Lire memory/operational/ads-config.md -> Customer ID
3. Lire memory/identity/offer.md -> offre, prix
4. Lire memory/identity/persona.md (section Client Idéal) -> audience
```

## Workflow

### Étape 1 : Objectif de la campagne

```
"On va créer ta campagne Google Ads. Quelques questions :

Question 1 : Quel est l'objectif ?
a) Générer des leads (formulaires, appels, demos)
b) Vendre un produit/service (e-commerce, page de vente)
c) Trafic vers le site web
d) Notoriété de marque

Question 2 : Quel budget quotidien ?
(Recommandé pour démarrer : 10-30 EUR/jour)

Question 3 : Quelle zone géographique ?
(Pays, régions, villes spécifiques)

Question 4 : URL de destination (landing page) ?"
```

### Étape 2 : Structure de la campagne

```
"Voici la structure que je te propose :

CAMPAGNE : [Nom basé sur l'offre]
- Type : Search
- Budget : [X] EUR/jour
- Zone : [géographie]
- Stratégie d'enchères : Maximize Conversions (si tracking installé)
                         ou Maximize Clicks (pour commencer)

GROUPE D'ANNONCES 1 : [Thème principal]
- Mots-clés : [5-10 mots-clés]
- Match type : Phrase match (équilibre volume/précision)

GROUPE D'ANNONCES 2 : [Thème secondaire] (optionnel)
- Mots-clés : [5-10 mots-clés]

ANNONCES : 3 variantes par groupe (pour A/B test)

Ça te convient ? Tu veux modifier la structure ?"
```

### Étape 3 : Mots-clés

Si pas de keywords, proposer `/google-keywords` d'abord.

Sinon, structurer les mots-clés :

```
MOTS-CLÉS DU GROUPE 1 :
| Mot-clé | Match type | Volume estimé | Concurrence |
|---------|-----------|--------------|-------------|
| "mot-clé 1" | Phrase | Élevé | Moyenne |
| "mot-clé 2" | Phrase | Moyen | Faible |
...

MOTS-CLÉS NÉGATIFS (à exclure) :
- gratuit
- emploi
- formation
- [mots-clés non pertinents]
```

### Étape 4 : Annonces

Utiliser les textes de `/ad-copy` si disponibles, sinon générer :

```
ANNONCE 1 (Bénéfice direct) :
H1: [30 car.] | H2: [30 car.] | H3: [30 car.]
D1: [90 car.]
D2: [90 car.]

ANNONCE 2 (Problème-solution) :
H1: [30 car.] | H2: [30 car.] | H3: [30 car.]
D1: [90 car.]
D2: [90 car.]

ANNONCE 3 (Social proof) :
H1: [30 car.] | H2: [30 car.] | H3: [30 car.]
D1: [90 car.]
D2: [90 car.]
```

### Étape 5 : Résumé et validation

```
"Voici le résumé complet de ta campagne :

CAMPAGNE : [nom]
- Budget : [X] EUR/jour ([X] EUR/mois estimé)
- Zone : [géographie]
- Enchères : [stratégie]
- Groupes : [nombre]
- Mots-clés : [nombre total]
- Annonces : [nombre]
- URL : [landing page]

COÛT ESTIMÉ :
- Budget mensuel : ~[X] EUR
- CPC moyen estimé : [X] EUR
- Clics estimés/mois : ~[X]

Tu confirmes la création ?"
```

### Étape 6 : Créer via GAQL

Utiliser `mcp__google-ads__execute_gaql_query` pour créer les éléments.

Note : la création de campagnes via GAQL est complexe. Si le MCP ne supporte pas la création directe, fournir les instructions pour créer manuellement dans l'interface Google Ads avec tous les paramètres préparés.

### Étape 7 : Logger dans Airtable

```
mcp__airtable__create_record(
  baseId, tableId=campagnes_table_id,
  fields: {
    "Nom": nom_campagne,
    "Plateforme": "Google Ads",
    "Statut": "Active",
    "Budget": budget_mensuel,
    "Date début": date_du_jour,
    "Notes": résumé_complet
  }
)
```

### Étape 8 : Suite

```
"Campagne créée !

Les premières 48h sont une période d'apprentissage.
Ne touche à rien pendant 3-5 jours pour laisser Google optimiser.

Prochaines étapes :
- /google-perf : vérifier les performances dans 3-5 jours
- /google-optimize : obtenir des recommandations d'optimisation
- /report : rapport complet de la campagne"
```

## Règles

- TOUJOURS afficher le budget MENSUEL estimé (pas juste quotidien)
- TOUJOURS inclure des mots-clés négatifs
- TOUJOURS créer minimum 3 annonces par groupe (A/B test)
- TOUJOURS rappeler la période d'apprentissage (3-5 jours)
- Les coûts sont en micros dans l'API (diviser par 1 000 000)
- NE PAS toucher à une campagne dans les 48h suivant le lancement
- TOUJOURS logger la campagne dans Airtable
