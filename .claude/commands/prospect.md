---
description: Recherche de leads qualifiés sur LinkedIn selon l'ICP défini. Scrape, filtre, dédupliqué, score et inséré dans le CRM Airtable.
---
# Prospection LinkedIn

Recherche des leads qualifiés sur LinkedIn et insertion dans le CRM.

## Quand activer

- L'utilisateur tape `/prospect`
- L'utilisateur demande de trouver des leads / prospects sur LinkedIn

## Prérequis

TOUJOURS vérifier AVANT de commencer :

```
1. Lire memory/identity/persona.md (section Client Ideal)
   - Si contient "[A CONFIGURER]" -> "Ton ICP n'est pas encore défini. Lance /onboarding d'abord."
   - Sinon : extraire titres, secteurs, localisation, critères d'exclusion

2. Lire memory/operational/config.md
   - Si contient "[A CONFIGURER]" -> "Ton CRM n'est pas encore configure. Lance /onboarding d'abord."
   - Sinon : extraire Base ID, Table Contacts ID, options des champs
```

## Workflow

### Étape 1 : Paramètres de session

```
"Combien de leads tu veux trouver aujourd'hui ?
(Rappel : chaque recherche donne ~10 résultats, je peux faire 5-8 recherches par session)

Suggestion : 30-50 leads par session

Tu veux cibler un segment spécifique pour cette session ?
(Exemples : 'juste les CEO dans le SaaS', 'coaches a Paris', 'tout mon ICP')
Ou on utilise tout ton ICP ?"
```

### Étape 2 : Générer les variantes de mots-clés

Lire les mots-clés depuis `memory/identity/persona.md (section Client Ideal)` section "Mots-clés de recherche LinkedIn".
Si pas assez de variantes, en générer automatiquement :

```
Strategies de variation :
- Titre exact : "CEO"
- Titre + qualificatif : "CEO founder"
- Titre en anglais complet : "Chief Executive Officer"
- Titre + secteur : "CEO tech digital"
- Titre + specialite : "CEO consulting"
- Titre alternatif : "managing director"
- Titre en francais : "directeur général"
- Titre + taille : "CEO startup"
```

### Étape 3 : Executer les recherches

```
Pour chaque variante de mots-clés :
  1. mcp__linkedin__search_people(keywords=variante, location=localisation_icp)
  2. Parser les résultats
  3. Filtrer selon les critères ICP :
     - Localisation correspond
     - Titre de poste correspond (ou proche)
     - Pas dans les critères d'exclusion de icp.md
  4. Ajouter a la liste des leads trouves
  5. Dedupliquer par nom complet
```

**En cas d'erreur `authentication_failed` :**
```
1. mcp__linkedin__close_session()
2. Retenter la recherche
3. Si ça persiste 2 fois : informer l'utilisateur de vérifier son cookie li_at
```

**Limiter a 5-6 recherches par session** pour eviter les limitations LinkedIn.

### Étape 4 : Scoring rapide

Pour chaque lead, calculer un score ICP (0-100) :

```
Score ICP = somme des critères :
- Titre correspond exactement a l'ICP : +40
- Titre partiellement similaire : +20
- Secteur correspond : +20
- Localisation correspond : +15
- Taille entreprise correspond : +15
- 2eme degre de connexion : +10
- 3eme degre ou plus : +0
```

### Étape 5 : Afficher les résultats

```
"J'ai trouve [X] leads uniques correspondant a ton ICP :

| # | Nom | Titre | Entreprise | Localisation | Score ICP |
|---|-----|-------|-----------|-------------|-----------|
| 1 | ... | ...   | ...       | ...         | 85        |
| 2 | ... | ...   | ...       | ...         | 72        |
...

[X] leads avec score > 70 (haute priorité)
[X] leads avec score 40-70 (moyenne priorité)
[X] leads avec score < 40 (basse priorité)

Tu veux que je les inséré dans ton CRM Airtable ?"
```

### Étape 6 : Inserer dans le CRM

Apres validation de l'utilisateur :

```
1. Lire config.md pour le Base ID et Table Contacts ID
2. Vérifier les doublons existants dans Airtable (par nom complet)
3. Pour chaque lead NOUVEAU, préparer le record :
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
5. Rapporter le résultat
```

### Étape 7 : Proposer la suite

```
"[X] leads inseres dans ton CRM ! ([Y] doublons ignores)

Prochaines étapes :
- /enrich : enrichir les profils avec plus de donnees LinkedIn
- /score : affiner le scoring de tes leads
- /icebreaker : générer des messages d'approche personnalisés
- /prospect : chercher encore plus de leads
- /crm : consulter et filtrer tes leads"
```

## Règles

- TOUJOURS dedupliquer avant insertion (vérifier par nom dans Airtable)
- TOUJOURS utiliser les options EXACTES des singleSelect depuis config.md
- TOUJOURS afficher les résultats et demander validation avant insertion
- TOUJOURS mettre la date au format YYYY-MM-DD
- JAMAIS inserer un lead sans Nom complet
- TOUJOURS scorer les leads avant insertion
- LIMITER a 5-6 recherches LinkedIn par session
