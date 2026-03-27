---
name: market-scan
description: Scanner un segment de marche pour identifier tendances, acteurs cles, et opportunites. Veille concurrentielle.
trigger_keywords:
  - market scan
  - scanner marche
  - veille marche
  - tendances marche
  - analyse marche
  - concurrence
related_skills:
  - research
  - audit
  - signals
  - icp
  - positioning
---

# Market Scan - Analyse de marche

Scanner un segment de marche pour tendances, acteurs cles, et opportunites.

## Quand activer

- L'utilisateur tape `/market-scan`
- L'utilisateur veut comprendre un segment de marche

## Pre-requis

```
1. LinkedIn MCP connecte
2. Lire memory/identity/icp.md -> pour contextualiser l'analyse
3. Lire memory/knowledge/competitors.md -> concurrents deja identifies
```

## Workflow

### Etape 1 : Definir le scan

```
"Quel marche tu veux scanner ?

1. Donne-moi le secteur/segment (ex: 'SaaS B2B France', 'coaching entrepreneur')
2. Zone geographique ? (ex: France, Europe, monde)
3. Qu'est-ce que tu cherches ?
   a) Acteurs cles du marche
   b) Tendances et sujets chauds
   c) Opportunites (niches sous-exploitees)
   d) Tout (scan complet)"
```

### Etape 2 : Recherche multi-angles

```
1. Recherche d'entreprises cles :
   mcp__linkedin__search_people(keywords="founder [secteur]")
   mcp__linkedin__search_people(keywords="CEO [secteur] [zone]")
   mcp__linkedin__search_people(keywords="[secteur] startup")

2. Pour les 5-10 entreprises les plus pertinentes :
   mcp__linkedin__get_company_profile(company_name)
   mcp__linkedin__get_company_posts(company_name)

3. Recherche de tendances :
   Analyser les posts recents des leaders pour identifier les themes recurrents
```

### Etape 3 : Rapport de marche

```
"=== SCAN MARCHE : [secteur] ===
Zone : [geographie] | Date : [date]

--- ACTEURS CLES ---

| Entreprise | Taille | Positionnement | Signal |
|-----------|--------|----------------|--------|
| [entreprise 1] | [X] employes | [positionnement] | [signal] |
| [entreprise 2] | [X] employes | [positionnement] | [signal] |
| [entreprise 3] | [X] employes | [positionnement] | [signal] |
| [entreprise 4] | [X] employes | [positionnement] | [signal] |
| [entreprise 5] | [X] employes | [positionnement] | [signal] |

--- LEADERS D'OPINION ---

| Nom | Poste | Entreprise | Audience LinkedIn |
|-----|-------|-----------|-------------------|
| [nom 1] | [poste] | [entreprise] | [engagement] |
| [nom 2] | [poste] | [entreprise] | [engagement] |

--- TENDANCES IDENTIFIEES ---

1. [Tendance 1] : [description + exemples de posts/entreprises]
2. [Tendance 2] : [description]
3. [Tendance 3] : [description]

--- OPPORTUNITES ---

1. [Opportunite 1] : [niche sous-exploitee ou besoin non couvert]
   Pourquoi : [justification basee sur les donnees]

2. [Opportunite 2] : [description]
   Pourquoi : [justification]

--- MENACES ---

1. [Menace 1] : [concurrent fort ou tendance defavorable]
2. [Menace 2] : [description]

--- POSITIONNEMENT RECOMMANDE ---

Base sur ce scan et ton ICP ([resume ICP]) :
- Differentiation possible : [comment se demarquer]
- Message cle : [proposition de valeur recommandee]
- Angle inexploite : [opportunite de positionnement]"
```

### Etape 4 : Sauvegarder

```
Sauvegarder dans memory/knowledge/market-insights.md :

## Scan [secteur] - [date]
- Acteurs cles : [liste]
- Tendances : [liste]
- Opportunites : [liste]
- Positionnement recommande : [resume]

Mettre a jour memory/knowledge/competitors.md si nouveaux concurrents identifies.
```

### Etape 5 : Suite

```
"Scan termine !

Prochaines etapes :
- /audit : analyser un concurrent en profondeur
- /positioning : affiner ton positionnement
- /research : analyser une entreprise specifique
- /prospect : prospecter dans ce marche
- /signals : detecter des signaux d'achat"
```

## Regles

- TOUJOURS analyser minimum 5 entreprises
- TOUJOURS identifier les tendances a partir des posts recents
- TOUJOURS proposer des opportunites actionnables
- TOUJOURS sauvegarder dans market-insights.md et competitors.md
- Varier les mots-cles LinkedIn (founder, CEO, head of, directeur)
- En cas d'erreur LinkedIn, close_session et retenter
- NE PAS inventer d'informations - indiquer clairement les limites des donnees
- Maximum 10 recherches LinkedIn par scan (rate limiting)
