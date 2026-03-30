---
description: Enrichir les leads existants avec des données LinkedIn détaillées - profil complet, posts récents, infos entreprise. Met a jour le CRM.
---
# Enrichissement des Leads

Enrichit les leads du CRM avec des données LinkedIn détaillées.

## Quand activer

- L'utilisateur tape `/enrich`
- L'utilisateur demande de compléter les infos d'un ou plusieurs leads

## Prérequis

```
1. Lire memory/operational/config.md
   - Extraire Base ID, Table Contacts ID

2. Vérifier qu'il y a des leads dans le CRM
   - mcp__airtable__list_records(baseId, tableId, maxRecords=5)
   - Si aucun lead -> "Ton CRM est vide. Lance /prospect d'abord."

3. Apify MCP (optionnel) - pour enrichissement email et données entreprise avancées
```

## Workflow

### Étape 1 : Sélectionner les leads a enrichir

```
"Quels leads tu veux enrichir ?

a) Les [X] leads sans données détaillées (recommandé)
b) Les leads 'Nouveau' uniquement
c) Un lead spécifique (donne-moi le nom)
d) Tous les leads (attention : prend du temps)

Note : l'enrichissement scrape le profil LinkedIn complet + les posts de l'entreprise.
Je recommandé de faire 10-15 leads par session."
```

### Étape 2 : Récupérer les leads du CRM

```
Selon le choix :
a) filterByFormula = OR({Secteur} = "", {LinkedIn URL} = "")
b) filterByFormula = {Statut} = "Nouveau"
c) filterByFormula = SEARCH("nom", {Nom complet})
d) Pas de filtre (limiter a 15)
```

### Étape 3 : Enrichir chaque lead

Pour chaque lead, dans l'ordre :

**3a. Profil LinkedIn complet :**
```
Si LinkedIn URL disponible :
  mcp__linkedin__get_person_profile(url=linkedin_url)
Sinon :
  mcp__linkedin__search_people(keywords="prenom nom entreprise")
  Prendre le premier résultat pertinent
```

Extraire :
- Titre complet et description
- Localisation precise
- Secteur d'activité
- Nombre de connexions
- Headline / bio
- Experience récente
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

**3c. Posts récents de l'entreprise :**
```
mcp__linkedin__get_company_posts(company_name=entreprise)

Extraire :
- 3-5 derniers posts
- Themes récurrents
- Annonces récentes (levée de fonds, recrutement, lancement produit)
```

**3d. Données complémentaires via Apify (si connecté) :**
```
Email professionnel :
  mcp__apify__run_actor(actorId="apify/email-finder", input={
    firstName: "[prenom]", lastName: "[nom]", company: "[entreprise]", domain: "[domaine site]"
  })
  -> Récupérer via mcp__apify__get_dataset_items(datasetId)

Données entreprise avancées :
  mcp__apify__run_actor(actorId="apify/linkedin-company-scraper", input={
    urls: ["[linkedin_url_entreprise]"]
  })
  -> Nombre exact d'employés, croissance, spécialités

Si Apify non connecté : ignorer cette étape (les données LinkedIn suffisent)
```

**En cas d'erreur `authentication_failed` :**
```
1. mcp__linkedin__close_session()
2. Attendre 2 secondes
3. Retenter
4. Si échec persistant : noter le lead comme "non enrichi" et continuer
```

### Étape 4 : Générer le résumé enrichi

Pour chaque lead, créer un résumé structure :

```
RESUME ENRICHI - [Nom complet]
- Poste : [titre complet]
- Entreprise : [nom] ([taille], [secteur])
- Localisation : [ville, pays]
- Bio : [headline LinkedIn]
- Contexte : [2-3 phrases résumé des infos clés]
- Signaux d'achat : [événements récents pertinents]
- Points d'accroche : [3 éléments pour personnaliser un message]
```

### Étape 5 : Mettre a jour le CRM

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
        "Email": email_si_trouvé_via_apify,
        "Notes": resume_enrichi + notes_existantes
      }
    }]
  )
```

### Étape 6 : Rapport d'enrichissement

```
"Enrichissement terminé !

[X] leads enrichis sur [Y] total :

| Nom | Entreprise | Taille | Secteur | Signaux |
|-----|-----------|--------|---------|---------|
| ... | ...       | 50-200 | SaaS    | Recrutement actif |
| ... | ...       | 1-10   | Conseil | Nouveau post sur LinkedIn |
...

[Z] leads non enrichis (profil introuvable ou erreur)

Prochaines étapes :
- /score : recalculer les scores ICP avec les nouvelles données
- /icebreaker : générer des messages personnalisés (les points d'accroche sont prêts)
- /crm : consulter tes leads enrichis"
```

## Règles

- LIMITER a 15 leads par session (rate limiting LinkedIn)
- TOUJOURS faire close_session en cas d'erreur auth
- NE PAS écraser les notes existantes (les ajouter en dessous)
- TOUJOURS afficher les résultats a l'utilisateur
- PRIORISER les leads avec score ICP élevé pour l'enrichissement
- NOTER les signaux d'achat (changement de poste, levée de fonds, recrutement)
