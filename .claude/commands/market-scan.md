---
description: Scanner un segment de marché pour identifier tendances, acteurs clés, et opportunités. Veille concurrentielle.
---
# Market Scan - Analyse de marche

Scanner un segment de marché pour tendances, acteurs clés, et opportunités.

## Quand activer

- L'utilisateur tape `/market-scan`
- L'utilisateur veut comprendre un segment de marche

## Prérequis

```
1. LinkedIn MCP connecté
2. Lire memory/identity/persona.md (section Client Idéal) -> pour contextualiser l'analyse
3. Lire memory/knowledge/competitors.md -> concurrents déjà identifiés
4. Firecrawl MCP (optionnel) - pour scraper les sites des concurrents
5. Apify MCP (optionnel) - pour données structurées (Google Maps, Crunchbase)
```

## Workflow

### Étape 1 : Définir le scan

```
"Quel marché tu veux scanner ?

1. Donne-moi le secteur/segment (ex: 'SaaS B2B France', 'coaching entrepreneur')
2. Zone géographique ? (ex: France, Europe, monde)
3. Qu'est-ce que tu cherches ?
   a) Acteurs clés du marche
   b) Tendances et sujets chauds
   c) Opportunités (niches sous-exploitées)
   d) Tout (scan complet)"
```

### Étape 2 : Recherche multi-angles

```
1. Recherche d'entreprises clés :
   mcp__linkedin__search_people(keywords="founder [secteur]")
   mcp__linkedin__search_people(keywords="CEO [secteur] [zone]")
   mcp__linkedin__search_people(keywords="[secteur] startup")

2. Pour les 5-10 entreprises les plus pertinentes :
   mcp__linkedin__get_company_profile(company_name)
   mcp__linkedin__get_company_posts(company_name)

3. Recherche de tendances :
   Analyser les posts récents des leaders pour identifier les thèmes récurrents

4. Sites web concurrents (si Firecrawl connecté) :
   Pour les 3-5 entreprises les plus pertinentes :
   mcp__firecrawl__scrape_url(url="[site concurrent]")
   -> Extraire : offre, pricing, positionnement, messaging
   Si Firecrawl non connecté : WebFetch sur les pages principales

5. Données marché structurées (si Apify connecté) :
   mcp__apify__run_actor(actorId="apify/google-maps-scraper", input={queries: ["[secteur] [zone]"]})
   -> Nombre d'entreprises, avis, localisation
   mcp__apify__run_actor(actorId="apify/crunchbase-scraper", input={query: "[secteur]"})
   -> Levées de fonds récentes, valorisations, investisseurs
   Si Apify non connecté : WebSearch pour ces données
```

### Étape 3 : Rapport de marche

```
"=== SCAN MARCHE : [secteur] ===
Zone : [geographie] | Date : [date]

--- ACTEURS CLES ---

| Entreprise | Taille | Positionnement | Signal |
|-----------|--------|----------------|--------|
| [entreprise 1] | [X] employés | [positionnement] | [signal] |
| [entreprise 2] | [X] employés | [positionnement] | [signal] |
| [entreprise 3] | [X] employés | [positionnement] | [signal] |
| [entreprise 4] | [X] employés | [positionnement] | [signal] |
| [entreprise 5] | [X] employés | [positionnement] | [signal] |

--- LEADERS D'OPINION ---

| Nom | Poste | Entreprise | Audience LinkedIn |
|-----|-------|-----------|-------------------|
| [nom 1] | [poste] | [entreprise] | [engagement] |
| [nom 2] | [poste] | [entreprise] | [engagement] |

--- TENDANCES IDENTIFIÉES ---

1. [Tendance 1] : [description + exemples de posts/entreprises]
2. [Tendance 2] : [description]
3. [Tendance 3] : [description]

--- OPPORTUNITES ---

1. [Opportunite 1] : [niche sous-exploitée ou besoin non couvert]
   Pourquoi : [justification basée sur les données]

2. [Opportunite 2] : [description]
   Pourquoi : [justification]

--- MENACES ---

1. [Menace 1] : [concurrent fort ou tendance défavorable]
2. [Menace 2] : [description]

--- POSITIONNEMENT RECOMMANDE ---

Base sur ce scan et ton ICP ([résumé ICP]) :
- Différenciation possible : [comment se démarquer]
- Message clé : [proposition de valeur recommandée]
- Angle inexploité : [opportunité de positionnement]"
```

### Étape 4 : Sauvegarder

```
Sauvegarder dans memory/knowledge/market-insights.md :

## Scan [secteur] - [date]
- Acteurs clés : [liste]
- Tendances : [liste]
- Opportunités : [liste]
- Positionnement recommandé : [résumé]

Mettre a jour memory/knowledge/competitors.md si nouveaux concurrents identifiés.
```

### Étape 5 : Suite

```
"Scan terminé !

Prochaines étapes :
- /audit : analyser un concurrent en profondeur
- /positioning : affiner ton positionnement
- /research : analyser une entreprise spécifique
- /prospect : prospecter dans ce marche
- /signals : détecter des signaux d'achat"
```

## Règles

- TOUJOURS analyser minimum 5 entreprises
- TOUJOURS identifier les tendances a partir des posts récents
- TOUJOURS proposer des opportunités actionnables
- TOUJOURS sauvegarder dans market-insights.md et competitors.md
- Varier les mots-clés LinkedIn (founder, CEO, head of, directeur)
- En cas d'erreur LinkedIn, close_session et retenter
- NE PAS inventer d'informations - indiquer clairement les limites des données
- Maximum 10 recherches LinkedIn par scan (rate limiting)
