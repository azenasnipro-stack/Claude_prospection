---
description: Dashboard global de Claude Growth OS. Affiche l'état de configuration, les campagnes actives, les métriques récentes, et les actions suggérées.
---
# Brain Status - Dashboard Global

Affiche un tableau de bord complet de l'état de Claude Growth OS.

## Quand activer

- L'utilisateur tape `/brain-status`
- Début de session pour comprendre l'état actuel
- Après un onboarding pour vérifier que tout est configuré

## Workflow

### Étape 1 : Lire la mémoire

Lire les fichiers suivants :
- `memory/brain.md` (index principal)
- `memory/identity/persona.md` (profil utilisateur)
- `memory/identity/persona.md (section Client Idéal)` (client idéal)
- `memory/identity/brand.md` (marque)
- `memory/identity/offer.md` (offre)
- `memory/operational/config.md` (config technique)
- `memory/operational/ads-config.md` (config ads)
- `memory/operational/campaigns-log.md` (historique campagnes)

### Étape 2 : Vérifier les MCPs

Tester chaque MCP disponible :

```
1. LinkedIn : mcp__linkedin__search_people(keywords="test")
2. Airtable : mcp__airtable__list_bases()
3. OpenRouter : echo $OPENROUTER_API_KEY (recommandé)
4. gws / Gmail : tenter mcp__gws__gmail_list ou equivalent (optionnel)
5. Google Ads : mcp__google-ads__list_accounts() (optionnel)
6. Meta Ads : tenter un appel basique (optionnel)
7. Firecrawl : tenter mcp__firecrawl__scrape_url(url="https://example.com") (optionnel)
8. Apify : tenter mcp__apify__list_actors(search="linkedin") (optionnel)
9. Cal.com : vérifier $CAL_API_KEY et $CAL_USERNAME (optionnel)
```

### Étape 3 : Lire les métriques CRM

Si Airtable est connecté et la base configurée :

```
1. Compter les leads par statut (Nouveau, Contacté, Répondu, RDV, Client, Perdu)
2. Lister les campagnes actives
3. Compter les visuels générés
4. Lister le contenu planifié
```

Utiliser `mcp__airtable__list_records` avec des filtres sur chaque table.

### Étape 4 : Afficher le dashboard

```
"=== CLAUDE GROWTH OS - STATUS ===

IDENTITÉ :
- Nom : [nom ou 'À configurer']
- Entreprise : [entreprise ou 'À configurer']
- Offre : [offre ou 'À configurer']

CIBLE (ICP) :
- Titres : [titres ou 'À configurer']
- Secteurs : [secteurs ou 'À configurer']
- Localisation : [localisation ou 'À configurer']

MARQUE :
- Couleurs : [couleurs ou 'À configurer']
- Style : [style ou 'À configurer']

CONNEXIONS :
- LinkedIn : [OK] / [Non connecté]
- Airtable : [OK] / [Non connecté]
- OpenRouter : [OK] / [Non configuré] (visuels IA)
- Gmail (gws) : [OK] / [Non configuré] (cold email)
- Google Ads : [OK] / [Non connecté] / [À configurer]
- Meta Ads : [OK] / [Non connecté] / [À configurer]
- Firecrawl : [OK] / [Non connecté] (web scraping avancé)
- Apify : [OK] / [Non connecté] (scrapers spécialisés)
- Cal.com : [OK] / [Non configuré] (prise de RDV)

CRM AIRTABLE :
- Base : [base_id ou 'Non configurée']
- Leads : [N] total ([n] nouveaux, [n] contactés, [n] intéressés, [n] qualifiés, [n] clients)
- Campagnes : [N] actives
- Visuels : [N] générés ([n] validés)
- Contenu : [N] pièces ([n] publiées, [n] planifiées)

CAMPAGNES ACTIVES :
[Liste des campagnes actives avec plateforme, budget, dépense, ROAS]
ou 'Aucune campagne active'

DERNIÈRE SESSION :
[Date et résumé de la dernière session depuis brain.md]

ACTIONS SUGGÉRÉES :
[Liste d'actions basées sur l'état actuel]"
```

### Étape 5 : Générer les actions suggérées

Logique de suggestion :

| Condition | Action suggérée |
|-----------|----------------|
| persona.md contient `[À CONFIGURER]` | "Lance `/onboarding` pour configurer ton profil" |
| 0 leads dans le CRM | "Lance `/prospect` pour trouver tes premiers leads" |
| Leads sans icebreaker | "Lance `/icebreaker` pour générer des messages d'approche" |
| Google Ads non connecté | "Lance `/google-ads-setup` pour connecter Google Ads" |
| Meta Ads non connecté | "Lance `/meta-ads-setup` pour connecter Meta Ads" |
| Pas de campagne active | "Lance `/google-campaign` ou `/meta-campaign` pour ta première campagne" |
| Pas de contenu planifié | "Lance `/content-plan` pour planifier ta semaine" |
| Dernière session > 7 jours | "Lance `/weekly` pour faire ta revue hebdomadaire" |
| Leads qualifiés sans suivi | "Lance `/followup` pour relancer tes leads chauds" |
| Campagne active sans visuels | "Lance `/visuel` pour créer des visuels publicitaires" |

## Règles

- TOUJOURS afficher le dashboard complet, même si des sections sont vides
- NE PAS bloquer si un MCP optionnel ne répond pas (timeout 5s)
- TOUJOURS proposer au moins une action suggérée
- Utiliser des indicateurs visuels clairs : [OK], [À configurer], [Non connecté]
- Si c'est la première utilisation (tout est `[À CONFIGURER]`), rediriger vers `/onboarding`
