---
name: prospect
description: Recherche de leads qualifies sur LinkedIn selon l'ICP defini. Scrape, filtre, deduplique, score et insere dans le CRM Airtable.
trigger_keywords:
  - prospect
  - prospecter
  - chercher leads
  - trouver leads
  - recherche linkedin
  - scraping
  - nouveaux leads
  - trouver prospects
related_skills:
  - onboarding
  - enrich
  - score
  - crm
  - icebreaker
---

# Prospection LinkedIn

Recherche des leads qualifies sur LinkedIn et insertion dans le CRM.

## Quand activer

- L'utilisateur tape `/prospect`
- L'utilisateur demande de trouver des leads / prospects sur LinkedIn

## Pre-requis

TOUJOURS verifier AVANT de commencer :

```
1. Lire memory/identity/icp.md
   - Si contient "[A CONFIGURER]" -> "Ton ICP n'est pas encore defini. Lance /onboarding d'abord."
   - Sinon : extraire titres, secteurs, localisation, criteres d'exclusion

2. Lire memory/operational/config.md
   - Si contient "[A CONFIGURER]" -> "Ton CRM n'est pas encore configure. Lance /onboarding d'abord."
   - Sinon : extraire Base ID, Table Leads ID, options des champs
```

## Workflow

### Etape 1 : Parametres de session

```
"Combien de leads tu veux trouver aujourd'hui ?
(Rappel : chaque recherche donne ~10 resultats, je peux faire 5-8 recherches par session)

Suggestion : 30-50 leads par session

Tu veux cibler un segment specifique pour cette session ?
(Exemples : 'juste les CEO dans le SaaS', 'coaches a Paris', 'tout mon ICP')
Ou on utilise tout ton ICP ?"
```

### Etape 2 : Generer les variantes de mots-cles

Lire les mots-cles depuis `memory/identity/icp.md` section "Mots-cles de recherche LinkedIn".
Si pas assez de variantes, en generer automatiquement :

```
Strategies de variation :
- Titre exact : "CEO"
- Titre + qualificatif : "CEO founder"
- Titre en anglais complet : "Chief Executive Officer"
- Titre + secteur : "CEO tech digital"
- Titre + specialite : "CEO consulting"
- Titre alternatif : "managing director"
- Titre en francais : "directeur general"
- Titre + taille : "CEO startup"
```

### Etape 3 : Executer les recherches

```
Pour chaque variante de mots-cles :
  1. mcp__linkedin__search_people(keywords=variante, location=localisation_icp)
  2. Parser les resultats
  3. Filtrer selon les criteres ICP :
     - Localisation correspond
     - Titre de poste correspond (ou proche)
     - Pas dans les criteres d'exclusion de icp.md
  4. Ajouter a la liste des leads trouves
  5. Dedupliquer par nom complet
```

**En cas d'erreur `authentication_failed` :**
```
1. mcp__linkedin__close_session()
2. Retenter la recherche
3. Si ca persiste 2 fois : informer l'utilisateur de verifier son cookie li_at
```

**Limiter a 5-6 recherches par session** pour eviter les limitations LinkedIn.

### Etape 4 : Scoring rapide

Pour chaque lead, calculer un score ICP (0-100) :

```
Score ICP = somme des criteres :
- Titre correspond exactement a l'ICP : +40
- Titre partiellement similaire : +20
- Secteur correspond : +20
- Localisation correspond : +15
- Taille entreprise correspond : +15
- 2eme degre de connexion : +10
- 3eme degre ou plus : +0
```

### Etape 5 : Afficher les resultats

```
"J'ai trouve [X] leads uniques correspondant a ton ICP :

| # | Nom | Titre | Entreprise | Localisation | Score ICP |
|---|-----|-------|-----------|-------------|-----------|
| 1 | ... | ...   | ...       | ...         | 85        |
| 2 | ... | ...   | ...       | ...         | 72        |
...

[X] leads avec score > 70 (haute priorite)
[X] leads avec score 40-70 (moyenne priorite)
[X] leads avec score < 40 (basse priorite)

Tu veux que je les insere dans ton CRM Airtable ?"
```

### Etape 6 : Inserer dans le CRM

Apres validation de l'utilisateur :

```
1. Lire config.md pour le Base ID et Table Leads ID
2. Verifier les doublons existants dans Airtable (par nom complet)
3. Pour chaque lead NOUVEAU, preparer le record :
   - Nom complet (obligatoire)
   - Prenom (extrait du nom complet)
   - Titre de poste (exact depuis LinkedIn)
   - Entreprise
   - Localisation
   - Secteur (deduire si possible)
   - LinkedIn URL (si disponible)
   - Source = "LinkedIn"
   - Statut = "Nouveau"
   - Score ICP = score calcule
   - Date d'ajout = date du jour (YYYY-MM-DD)
   - Notes : variante de recherche utilisee
4. Inserer via mcp__airtable__create_record (max 8 en parallele)
5. Rapporter le resultat
```

### Etape 7 : Proposer la suite

```
"[X] leads inseres dans ton CRM ! ([Y] doublons ignores)

Prochaines etapes :
- /enrich : enrichir les profils avec plus de donnees LinkedIn
- /score : affiner le scoring de tes leads
- /icebreaker : generer des messages d'approche personnalises
- /prospect : chercher encore plus de leads
- /crm : consulter et filtrer tes leads"
```

## Regles

- TOUJOURS dedupliquer avant insertion (verifier par nom dans Airtable)
- TOUJOURS utiliser les options EXACTES des singleSelect depuis config.md
- TOUJOURS afficher les resultats et demander validation avant insertion
- TOUJOURS mettre la date au format YYYY-MM-DD
- JAMAIS inserer un lead sans Nom complet
- TOUJOURS scorer les leads avant insertion
- LIMITER a 5-6 recherches LinkedIn par session
