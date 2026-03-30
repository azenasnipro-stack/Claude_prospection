---
description: Dashboard global de Claude Growth OS. Affiche l'état de configuration, les campagnes actives, les métriques récentes, et les actions suggérées.
---
# Brain Status - Dashboard Global

Affiche un tableau de bord complet de l'état de Claude Growth OS.

## Quand activer

- L'utilisateur tape `/brain-status`
- Debut de session pour comprendre l'etat actuel
- Apres un onboarding pour vérifier que tout est configure

## Workflow

### Étape 1 : Lire la mémoire

Lire les fichiers suivants :
- `memory/brain.md` (index principal)
- `memory/identity/persona.md` (profil utilisateur)
- `memory/identity/persona.md (section Client Ideal)` (client ideal)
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
```

### Étape 3 : Lire les métriques CRM

Si Airtable est connecté et la base configuree :

```
1. Compter les leads par statut (Nouveau, Contacté, Repondu, RDV, Client, Perdu)
2. Lister les campagnes actives
3. Compter les visuels générés
4. Lister le contenu planifié
```

Utiliser `mcp__airtable__list_records` avec des filtres sur chaque table.

### Étape 4 : Afficher le dashboard

```
"=== CLAUDE GROWTH OS - STATUS ===

IDENTITE :
- Nom : [nom ou 'A configurer']
- Entreprise : [entreprise ou 'A configurer']
- Offre : [offre ou 'A configurer']

CIBLE (ICP) :
- Titres : [titres ou 'A configurer']
- Secteurs : [secteurs ou 'A configurer']
- Localisation : [localisation ou 'A configurer']

MARQUE :
- Couleurs : [couleurs ou 'A configurer']
- Style : [style ou 'A configurer']

CONNEXIONS :
- LinkedIn : [OK] / [Non connecté]
- Airtable : [OK] / [Non connecté]
- OpenRouter : [OK] / [Non configure] (visuels et videos IA)
- Gmail (gws) : [OK] / [Non configure] (cold email)
- Google Ads : [OK] / [Non connecté] / [A configurer]
- Meta Ads : [OK] / [Non connecté] / [A configurer]

CRM AIRTABLE :
- Base : [base_id ou 'Non configuree']
- Leads : [N] total ([n] nouveaux, [n] contactes, [n] intéressés, [n] qualifiés, [n] clients)
- Campagnes : [N] actives
- Visuels : [N] générés ([n] valides)
- Contenu : [N] pieces ([n] publiees, [n] planifiees)

CAMPAGNES ACTIVES :
[Liste des campagnes actives avec plateforme, budget, dépense, ROAS]
ou 'Aucune campagne active'

DERNIERE SESSION :
[Date et résumé de la dernière session depuis brain.md]

ACTIONS SUGGEREES :
[Liste d'actions basées sur l'etat actuel]"
```

### Étape 5 : Générer les actions suggérées

Logique de suggestion :

| Condition | Action suggeree |
|-----------|----------------|
| persona.md contient `[A CONFIGURER]` | "Lance `/onboarding` pour configurer ton profil" |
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
- NE PAS bloquer si un MCP optionnel ne repond pas (timeout 5s)
- TOUJOURS proposer au moins une action suggeree
- Utiliser des indicateurs visuels clairs : [OK], [A configurer], [Non connecté]
- Si c'est la première utilisation (tout est `[A CONFIGURER]`), rediriger vers `/onboarding`
