---
name: research
description: Recherche approfondie d'une entreprise. Profil LinkedIn, posts recents, equipe cle, signaux d'achat. Intelligence commerciale.
trigger_keywords:
  - research
  - recherche entreprise
  - analyser entreprise
  - intelligence commerciale
  - profil entreprise
related_skills:
  - prospect
  - audit
  - signals
  - market-scan
  - enrich
---

# Research Company - Intelligence commerciale

Recherche approfondie d'une entreprise pour preparer un contact ou analyser un prospect.

## Quand activer

- L'utilisateur tape `/research`
- L'utilisateur veut des informations detaillees sur une entreprise

## Pre-requis

```
1. LinkedIn MCP connecte
   Si erreur auth -> mcp__linkedin__close_session() puis retenter
```

## Workflow

### Etape 1 : Cible

```
"Quelle entreprise tu veux analyser ?

Donne-moi le nom de l'entreprise (ou l'URL LinkedIn)."
```

### Etape 2 : Collecte des donnees

```
1. Profil entreprise :
   mcp__linkedin__get_company_profile(company_name, sections="posts,jobs")

2. Posts recents :
   mcp__linkedin__get_company_posts(company_name)

3. Decision-makers :
   mcp__linkedin__search_people(keywords="[poste cible] [entreprise]")
```

### Etape 3 : Rapport d'intelligence

```
"=== RAPPORT D'INTELLIGENCE ===
Entreprise : [nom]

--- PROFIL ---
Secteur : [secteur]
Taille : [nombre employes]
Localisation : [siege]
Site web : [url]
Description : [resume en 2-3 lignes]

--- ACTIVITE RECENTE ---
Derniers posts LinkedIn :
1. [date] : [resume du post] ([X] reactions)
2. [date] : [resume du post] ([X] reactions)
3. [date] : [resume du post] ([X] reactions)

Themes recurrents : [themes identifies]

--- EQUIPE CLE ---
| Nom | Poste | Pertinence |
|-----|-------|------------|
| [nom 1] | [poste] | [haute/moyenne] |
| [nom 2] | [poste] | [haute/moyenne] |
| [nom 3] | [poste] | [haute/moyenne] |

--- RECRUTEMENT ---
Postes ouverts : [X]
Postes notables :
- [poste 1] -> [signal : croissance, nouveau departement, etc.]
- [poste 2] -> [signal]

--- SIGNAUX D'ACHAT ---
[Si recrutement actif] : Croissance -> besoin potentiel de [ton offre]
[Si posts sur un sujet lie] : Interet pour [sujet] -> opportunite
[Si changement de direction] : Nouveau [poste] -> possible revision des fournisseurs
[Si levee de fonds] : Budget disponible pour investir

--- ANGLE D'APPROCHE RECOMMANDE ---
Sujet : [sujet pertinent base sur l'activite recente]
Hook : [accroche personnalisee]
Timing : [pourquoi maintenant]"
```

### Etape 4 : Actions

```
"Que veux-tu faire avec ces infos ?

a) Contacter un decision-maker -> /icebreaker [nom]
b) Ajouter l'entreprise et les contacts au CRM -> /crm
c) Analyser un concurrent de cette entreprise -> /research
d) Chercher d'autres entreprises similaires -> /prospect
e) Sauvegarder pour plus tard"
```

## Regles

- TOUJOURS collecter profil + posts + decision-makers
- TOUJOURS identifier les signaux d'achat
- TOUJOURS proposer un angle d'approche personnalise
- En cas d'erreur LinkedIn, close_session et retenter UNE fois
- NE PAS inventer d'informations non trouvees sur LinkedIn
- Indiquer clairement quand une info n'est pas disponible
