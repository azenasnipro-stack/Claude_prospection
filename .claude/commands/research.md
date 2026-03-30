---
description: Recherche approfondie d'une entreprise. Profil LinkedIn, posts récents, equipe clé, signaux d'achat. Intelligence commerciale.
---
# Research Company - Intelligence commerciale

Recherche approfondie d'une entreprise pour préparer un contact ou analyser un prospect.

## Quand activer

- L'utilisateur tape `/research`
- L'utilisateur veut des informations détaillées sur une entreprise

## Prérequis

```
1. LinkedIn MCP connecté
   Si erreur auth -> mcp__linkedin__close_session() puis retenter
```

## Workflow

### Étape 1 : Cible

```
"Quelle entreprise tu veux analyser ?

Donne-moi le nom de l'entreprise (ou l'URL LinkedIn)."
```

### Étape 2 : Collecte des donnees

```
1. Profil entreprise :
   mcp__linkedin__get_company_profile(company_name, sections="posts,jobs")

2. Posts récents :
   mcp__linkedin__get_company_posts(company_name)

3. Décision-makers :
   mcp__linkedin__search_people(keywords="[poste cible] [entreprise]")
```

### Étape 3 : Rapport d'intelligence

```
"=== RAPPORT D'INTELLIGENCE ===
Entreprise : [nom]

--- PROFIL ---
Secteur : [secteur]
Taille : [nombre employes]
Localisation : [siege]
Site web : [url]
Description : [résumé en 2-3 lignes]

--- ACTIVITE RECENTE ---
Derniers posts LinkedIn :
1. [date] : [résumé du post] ([X] reactions)
2. [date] : [résumé du post] ([X] reactions)
3. [date] : [résumé du post] ([X] reactions)

Themes récurrents : [themes identifies]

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
[Si posts sur un sujet lie] : Intérêt pour [sujet] -> opportunité
[Si changement de direction] : Nouveau [poste] -> possible revision des fournisseurs
[Si levée de fonds] : Budget disponible pour investir

--- ANGLE D'APPROCHE RECOMMANDE ---
Sujet : [sujet pertinent base sur l'activité recente]
Hook : [accroche personnalisée]
Timing : [pourquoi maintenant]"
```

### Étape 4 : Actions

```
"Que veux-tu faire avec ces infos ?

a) Contacter un décision-maker -> /icebreaker [nom]
b) Ajouter l'entreprise et les contacts au CRM -> /crm
c) Analyser un concurrent de cette entreprise -> /research
d) Chercher d'autres entreprises similaires -> /prospect
e) Sauvegarder pour plus tard"
```

## Règles

- TOUJOURS collecter profil + posts + décision-makers
- TOUJOURS identifier les signaux d'achat
- TOUJOURS proposer un angle d'approche personnalisé
- En cas d'erreur LinkedIn, close_session et retenter UNE fois
- NE PAS inventer d'informations non trouvees sur LinkedIn
- Indiquer clairement quand une info n'est pas disponible
