---
name: enrich
description: Enrichir les leads existants avec des donnees LinkedIn detaillees - profil complet, posts recents, infos entreprise. Met a jour le CRM.
trigger_keywords:
  - enrich
  - enrichir
  - completer
  - profil complet
  - donnees supplementaires
  - scraper profil
  - plus d'infos
related_skills:
  - prospect
  - score
  - icebreaker
  - crm
---

# Enrichissement des Leads

Enrichit les leads du CRM avec des donnees LinkedIn detaillees.

## Quand activer

- L'utilisateur tape `/enrich`
- L'utilisateur demande de completer les infos d'un ou plusieurs leads

## Pre-requis

```
1. Lire memory/operational/config.md
   - Extraire Base ID, Table Leads ID

2. Verifier qu'il y a des leads dans le CRM
   - mcp__airtable__list_records(baseId, tableId, maxRecords=5)
   - Si aucun lead -> "Ton CRM est vide. Lance /prospect d'abord."
```

## Workflow

### Etape 1 : Selectionner les leads a enrichir

```
"Quels leads tu veux enrichir ?

a) Les [X] leads sans donnees detaillees (recommande)
b) Les leads 'Nouveau' uniquement
c) Un lead specifique (donne-moi le nom)
d) Tous les leads (attention : prend du temps)

Note : l'enrichissement scrape le profil LinkedIn complet + les posts de l'entreprise.
Je recommande de faire 10-15 leads par session."
```

### Etape 2 : Recuperer les leads du CRM

```
Selon le choix :
a) filterByFormula = OR({Secteur} = "", {LinkedIn URL} = "")
b) filterByFormula = {Statut} = "Nouveau"
c) filterByFormula = SEARCH("nom", {Nom complet})
d) Pas de filtre (limiter a 15)
```

### Etape 3 : Enrichir chaque lead

Pour chaque lead, dans l'ordre :

**3a. Profil LinkedIn complet :**
```
Si LinkedIn URL disponible :
  mcp__linkedin__get_person_profile(url=linkedin_url)
Sinon :
  mcp__linkedin__search_people(keywords="prenom nom entreprise")
  Prendre le premier resultat pertinent
```

Extraire :
- Titre complet et description
- Localisation precise
- Secteur d'activite
- Nombre de connexions
- Headline / bio
- Experience recente
- Formation

**3b. Profil entreprise :**
```
Si entreprise connue :
  mcp__linkedin__get_company_profile(company_name=entreprise)

Extraire :
- Taille de l'entreprise
- Secteur
- Description
- Site web
- Localisation siege
```

**3c. Posts recents de l'entreprise :**
```
mcp__linkedin__get_company_posts(company_name=entreprise)

Extraire :
- 3-5 derniers posts
- Themes recurents
- Annonces recentes (levee de fonds, recrutement, lancement produit)
```

**En cas d'erreur `authentication_failed` :**
```
1. mcp__linkedin__close_session()
2. Attendre 2 secondes
3. Retenter
4. Si echec persistant : noter le lead comme "non enrichi" et continuer
```

### Etape 4 : Generer le resume enrichi

Pour chaque lead, creer un resume structure :

```
RESUME ENRICHI - [Nom complet]
- Poste : [titre complet]
- Entreprise : [nom] ([taille], [secteur])
- Localisation : [ville, pays]
- Bio : [headline LinkedIn]
- Contexte : [2-3 phrases resume des infos cles]
- Signaux d'achat : [evenements recents pertinents]
- Points d'accroche : [3 elements pour personnaliser un message]
```

### Etape 5 : Mettre a jour le CRM

```
Pour chaque lead enrichi :
  mcp__airtable__update_records(
    baseId, tableId,
    records: [{
      id: record_id,
      fields: {
        "Titre de poste": titre_complet,
        "Secteur": secteur,
        "Localisation": localisation_precise,
        "LinkedIn URL": url_linkedin,
        "Notes": resume_enrichi + notes_existantes
      }
    }]
  )
```

### Etape 6 : Rapport d'enrichissement

```
"Enrichissement termine !

[X] leads enrichis sur [Y] total :

| Nom | Entreprise | Taille | Secteur | Signaux |
|-----|-----------|--------|---------|---------|
| ... | ...       | 50-200 | SaaS    | Recrutement actif |
| ... | ...       | 1-10   | Conseil | Nouveau post sur LinkedIn |
...

[Z] leads non enrichis (profil introuvable ou erreur)

Prochaines etapes :
- /score : recalculer les scores ICP avec les nouvelles donnees
- /icebreaker : generer des messages personnalises (les points d'accroche sont prets)
- /crm : consulter tes leads enrichis"
```

## Regles

- LIMITER a 15 leads par session (rate limiting LinkedIn)
- TOUJOURS faire close_session en cas d'erreur auth
- NE PAS ecraser les notes existantes (les ajouter en dessous)
- TOUJOURS afficher les resultats a l'utilisateur
- PRIORISER les leads avec score ICP eleve pour l'enrichissement
- NOTER les signaux d'achat (changement de poste, levee de fonds, recrutement)
