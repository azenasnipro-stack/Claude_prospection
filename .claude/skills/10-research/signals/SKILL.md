---
name: signals
description: Detecter les signaux d'achat sur LinkedIn. Changements de poste, levees de fonds, recrutement, posts d'intention. Identifier les prospects chauds.
trigger_keywords:
  - signals
  - signaux achat
  - signaux business
  - intent signals
  - detecter signaux
  - prospects chauds
related_skills:
  - research
  - prospect
  - market-scan
  - enrich
  - score
---

# Signal Detect - Detection de signaux d'achat

Detecter les signaux d'achat sur LinkedIn pour identifier les prospects les plus susceptibles d'acheter maintenant.

## Quand activer

- L'utilisateur tape `/signals`
- L'utilisateur veut identifier des prospects chauds

## Pre-requis

```
1. LinkedIn MCP connecte
2. Lire memory/identity/icp.md -> profil client ideal
3. Lire memory/identity/offer.md -> offre (pour matcher les signaux)
```

## Workflow

### Etape 1 : Types de signaux

```
"On va detecter des signaux d'achat sur LinkedIn.

Quels signaux tu veux chercher ?
a) CHANGEMENTS DE POSTE : nouvelles prises de fonction (decision-makers)
b) RECRUTEMENT : entreprises qui recrutent (= croissance = budget)
c) LEVEES DE FONDS : entreprises qui ont leve (= budget disponible)
d) POSTS D'INTENTION : personnes qui parlent d'un besoin lie a ton offre
e) TOUS LES SIGNAUX (scan complet)

Zone geographique ? (defaut : [zone ICP])"
```

### Etape 2 : Detection

**CHANGEMENTS DE POSTE :**
```
Rechercher :
mcp__linkedin__search_people(keywords="nouveau poste [titre ICP]")
mcp__linkedin__search_people(keywords="just started [titre ICP]")
mcp__linkedin__search_people(keywords="nouvellement nomme [titre ICP]")

Pour chaque resultat pertinent :
mcp__linkedin__get_person_profile(username, sections="experience")
Verifier : date de debut du poste actuel < 90 jours
```

**RECRUTEMENT :**
```
Rechercher les postes ouverts lies a l'offre :
mcp__linkedin__search_jobs(keywords="[mots-cles lies a l'offre]", location="[zone]")

Pour chaque entreprise qui recrute :
mcp__linkedin__get_company_profile(company_name, sections="jobs")
Identifier le decision-maker :
mcp__linkedin__search_people(keywords="[titre decision-maker] [entreprise]")
```

**POSTS D'INTENTION :**
```
Rechercher les personnes qui parlent du probleme que tu resous :
mcp__linkedin__search_people(keywords="[probleme ICP] [secteur]")

Pour les profils interessants :
mcp__linkedin__get_person_profile(username)
Analyser le contexte et la pertinence
```

### Etape 3 : Rapport de signaux

```
"=== SIGNAUX D'ACHAT DETECTES ===
Date : [date] | Zone : [geographie]

--- CHANGEMENTS DE POSTE ---
| Nom | Nouveau poste | Entreprise | Depuis | Pertinence |
|-----|--------------|-----------|--------|------------|
| [nom] | [poste] | [entreprise] | [date] | Haute |
| [nom] | [poste] | [entreprise] | [date] | Moyenne |

Signal : Un nouveau [titre] a souvent besoin de [ton offre] dans ses 90 premiers jours.

--- RECRUTEMENT ACTIF ---
| Entreprise | Postes ouverts | Signal | Decision-maker |
|-----------|---------------|--------|----------------|
| [entreprise] | [X] postes [type] | Croissance [departement] | [nom, poste] |

Signal : Recruter [X] [postes] = budget et besoin de [ton offre].

--- POSTS D'INTENTION ---
| Nom | Entreprise | Sujet du post | Engagement |
|-----|-----------|--------------|------------|
| [nom] | [entreprise] | [resume] | [X] reactions |

Signal : Parle publiquement de [probleme] = conscience du besoin.

--- TOP 5 PROSPECTS CHAUDS ---

| # | Nom | Entreprise | Signal | Score | Action recommandee |
|---|-----|-----------|--------|-------|-------------------|
| 1 | [nom] | [entreprise] | [signal] | [score] | Contacter maintenant |
| 2 | [nom] | [entreprise] | [signal] | [score] | Contacter cette semaine |
| 3 | [nom] | [entreprise] | [signal] | [score] | Surveiller |
| 4 | [nom] | [entreprise] | [signal] | [score] | Surveiller |
| 5 | [nom] | [entreprise] | [signal] | [score] | Ajouter au CRM |

SCORING DES SIGNAUX :
- Changement de poste < 30 jours : +30 points
- Changement de poste 30-90 jours : +20 points
- Recrutement actif dans ton domaine : +25 points
- Post d'intention sur le probleme : +35 points
- Entreprise en croissance (levee/recrutement) : +15 points"
```

### Etape 4 : Actions

```
"Que veux-tu faire ?

a) Contacter les prospects chauds -> /icebreaker [noms]
b) Ajouter tous les prospects au CRM -> /crm
c) Enrichir les profils -> /enrich
d) Rechercher une entreprise en detail -> /research [nom]
e) Programmer un scan regulier -> /trigger (alerte signaux hebdo)
f) Sauvegarder les signaux"
```

### Etape 5 : Sauvegarde

```
Si l'utilisateur veut sauvegarder :

1. Ajouter les prospects au CRM Airtable avec le signal detecte dans les Notes

2. Sauvegarder dans memory/knowledge/market-insights.md :
   "## Signaux [date]
   - [X] changements de poste detectes
   - [X] entreprises en recrutement
   - [X] posts d'intention
   - Top signal : [description]"
```

## Regles

- TOUJOURS scorer les signaux pour prioriser
- TOUJOURS proposer un top 5 des prospects les plus chauds
- TOUJOURS recommander une action concrete pour chaque prospect
- En cas d'erreur LinkedIn, close_session et retenter
- Maximum 10 recherches LinkedIn par session de detection
- NE PAS inventer de signaux - se baser uniquement sur les donnees LinkedIn
- Les changements de poste > 90 jours sont des signaux faibles (a indiquer)
- TOUJOURS contextualiser le signal par rapport a l'offre de l'utilisateur
