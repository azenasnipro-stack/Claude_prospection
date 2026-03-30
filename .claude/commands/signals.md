---
description: Détecter les signaux d'achat sur LinkedIn. Changements de poste, levées de fonds, recrutement, posts d'intention. Identifier les prospects chauds.
---
# Signal Detect - Détection de signaux d'achat

Détecter les signaux d'achat sur LinkedIn pour identifier les prospects les plus susceptibles d'acheter maintenant.

## Quand activer

- L'utilisateur tape `/signals`
- L'utilisateur veut identifier des prospects chauds

## Prérequis

```
1. LinkedIn MCP connecté
2. Lire memory/identity/persona.md (section Client Idéal) -> profil client idéal
3. Lire memory/identity/offer.md -> offre (pour matcher les signaux)
4. Apify MCP (optionnel) - pour détecter levées de fonds et recrutement au-delà de LinkedIn
```

## Workflow

### Étape 1 : Types de signaux

```
"On va détecter des signaux d'achat sur LinkedIn.

Quels signaux tu veux chercher ?
a) CHANGEMENTS DE POSTE : nouvelles prises de fonction (décision-makers)
b) RECRUTEMENT : entreprises qui recrutent (= croissance = budget)
c) LEVÉES DE FONDS : entreprises qui ont levé (= budget disponible)
d) POSTS D'INTENTION : personnes qui parlent d'un besoin lié à ton offre
e) TOUS LES SIGNAUX (scan complet)

Zone géographique ? (défaut : [zone ICP])"
```

### Étape 2 : Détection

**CHANGEMENTS DE POSTE :**
```
Rechercher :
mcp__linkedin__search_people(keywords="nouveau poste [titre ICP]")
mcp__linkedin__search_people(keywords="just started [titre ICP]")
mcp__linkedin__search_people(keywords="nouvellement nommé [titre ICP]")

Pour chaque résultat pertinent :
mcp__linkedin__get_person_profile(username, sections="experience")
Vérifier : date de début du poste actuel < 90 jours
```

**RECRUTEMENT :**
```
Rechercher les postes ouverts liés à l'offre :
mcp__linkedin__search_jobs(keywords="[mots-clés liés à l'offre]", location="[zone]")

Pour chaque entreprise qui recrute :
mcp__linkedin__get_company_profile(company_name, sections="jobs")
Identifier le décision-maker :
mcp__linkedin__search_people(keywords="[titre décision-maker] [entreprise]")
```

**LEVÉES DE FONDS (si Apify connecté) :**
```
mcp__apify__run_actor(actorId="apify/crunchbase-scraper", input={
  query: "[secteur ICP]", fundingRound: "recent"
})
-> Récupérer via mcp__apify__get_dataset_items(datasetId)
-> Identifier les entreprises qui ont levé dans les 6 derniers mois
-> Croiser avec l'ICP pour identifier les prospects pertinents

Si Apify non connecté : WebSearch("[secteur] levée de fonds 2026") en fallback
```

**POSTS D'INTENTION :**
```
Rechercher les personnes qui parlent du problème que tu résous :
mcp__linkedin__search_people(keywords="[problème ICP] [secteur]")

Pour les profils intéressants :
mcp__linkedin__get_person_profile(username)
Analyser le contexte et la pertinence
```

### Étape 3 : Rapport de signaux

```
"=== SIGNAUX D'ACHAT DÉTECTÉS ===
Date : [date] | Zone : [géographie]

--- CHANGEMENTS DE POSTE ---
| Nom | Nouveau poste | Entreprise | Depuis | Pertinence |
|-----|--------------|-----------|--------|------------|
| [nom] | [poste] | [entreprise] | [date] | Haute |
| [nom] | [poste] | [entreprise] | [date] | Moyenne |

Signal : Un nouveau [titre] a souvent besoin de [ton offre] dans ses 90 premiers jours.

--- RECRUTEMENT ACTIF ---
| Entreprise | Postes ouverts | Signal | Décision-maker |
|-----------|---------------|--------|----------------|
| [entreprise] | [X] postes [type] | Croissance [département] | [nom, poste] |

Signal : Recruter [X] [postes] = budget et besoin de [ton offre].

--- POSTS D'INTENTION ---
| Nom | Entreprise | Sujet du post | Engagement |
|-----|-----------|--------------|------------|
| [nom] | [entreprise] | [résumé] | [X] réactions |

Signal : Parle publiquement de [problème] = conscience du besoin.

--- TOP 5 PROSPECTS CHAUDS ---

| # | Nom | Entreprise | Signal | Score | Action recommandée |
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
- Post d'intention sur le problème : +35 points
- Entreprise en croissance (levée/recrutement) : +15 points
- Levée de fonds récente (via Apify/Crunchbase) : +25 points"
```

### Étape 4 : Actions

```
"Que veux-tu faire ?

a) Contacter les prospects chauds -> /icebreaker [noms]
b) Ajouter tous les prospects au CRM -> /crm
c) Enrichir les profils -> /enrich
d) Rechercher une entreprise en détail -> /research [nom]
e) Programmer un scan régulier -> /trigger (alerte signaux hebdo)
f) Sauvegarder les signaux"
```

### Étape 5 : Sauvegarde

```
Si l'utilisateur veut sauvegarder :

1. Ajouter les prospects au CRM Airtable avec le signal détecté dans les Notes

2. Sauvegarder dans memory/knowledge/market-insights.md :
   "## Signaux [date]
   - [X] changements de poste détectés
   - [X] entreprises en recrutement
   - [X] posts d'intention
   - Top signal : [description]"
```

## Règles

- TOUJOURS scorer les signaux pour prioriser
- TOUJOURS proposer un top 5 des prospects les plus chauds
- TOUJOURS recommander une action concrète pour chaque prospect
- En cas d'erreur LinkedIn, close_session et retenter
- Maximum 10 recherches LinkedIn par session de détection
- NE PAS inventer de signaux - se baser uniquement sur les données LinkedIn
- Les changements de poste > 90 jours sont des signaux faibles (à indiquer)
- TOUJOURS contextualiser le signal par rapport à l'offre de l'utilisateur
