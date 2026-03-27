---
name: brain-status
description: Dashboard global du GTM Growth Brain. Affiche l'etat de configuration, les campagnes actives, les metriques recentes, et les actions suggerees.
trigger_keywords:
  - brain-status
  - status
  - etat
  - dashboard
  - check
  - verification
related_skills:
  - onboarding
  - dashboard
  - memory-save
---

# Brain Status - Dashboard Global

Affiche un tableau de bord complet de l'etat du GTM Growth Brain.

## Quand activer

- L'utilisateur tape `/brain-status`
- Debut de session pour comprendre l'etat actuel
- Apres un onboarding pour verifier que tout est configure

## Workflow

### Etape 1 : Lire la memoire

Lire les fichiers suivants :
- `memory/brain.md` (index principal)
- `memory/identity/persona.md` (profil utilisateur)
- `memory/identity/icp.md` (client ideal)
- `memory/identity/brand.md` (marque)
- `memory/identity/offer.md` (offre)
- `memory/operational/config.md` (config technique)
- `memory/operational/ads-config.md` (config ads)
- `memory/operational/campaigns-log.md` (historique campagnes)

### Etape 2 : Verifier les MCPs

Tester chaque MCP disponible :

```
1. LinkedIn : mcp__linkedin__search_people(keywords="test", limit=1)
2. Airtable : mcp__airtable__list_bases()
3. Google Ads : mcp__google-ads__list_accounts() (optionnel)
4. Meta Ads : tenter un appel basique (optionnel)
5. n8n : mcp__n8n-mcp__n8n_health_check() (optionnel)
6. Resend : optionnel
7. PostHog : optionnel
```

### Etape 3 : Lire les metriques CRM

Si Airtable est connecte et la base configuree :

```
1. Compter les leads par statut (Nouveau, Contacte, Interesse, Qualifie, Client, Perdu)
2. Lister les campagnes actives
3. Compter les visuels generes
4. Lister le contenu planifie
```

Utiliser `mcp__airtable__list_records` avec des filtres sur chaque table.

### Etape 4 : Afficher le dashboard

```
"=== GTM GROWTH BRAIN - STATUS ===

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

CONNEXIONS MCP :
- LinkedIn : [OK] / [Non connecte]
- Airtable : [OK] / [Non connecte]
- Google Ads : [OK] / [Non connecte] / [A configurer]
- Meta Ads : [OK] / [Non connecte] / [A configurer]
- n8n : [OK] / [Optionnel]
- Resend : [OK] / [Optionnel]
- PostHog : [OK] / [Optionnel]

CRM AIRTABLE :
- Base : [base_id ou 'Non configuree']
- Leads : [N] total ([n] nouveaux, [n] contactes, [n] interesses, [n] qualifies, [n] clients)
- Campagnes : [N] actives
- Visuels : [N] generes ([n] valides)
- Contenu : [N] pieces ([n] publiees, [n] planifiees)

CAMPAGNES ACTIVES :
[Liste des campagnes actives avec plateforme, budget, depense, ROAS]
ou 'Aucune campagne active'

DERNIERE SESSION :
[Date et resume de la derniere session depuis brain.md]

ACTIONS SUGGEREES :
[Liste d'actions basees sur l'etat actuel]"
```

### Etape 5 : Generer les actions suggerees

Logique de suggestion :

| Condition | Action suggeree |
|-----------|----------------|
| persona.md contient `[A CONFIGURER]` | "Lance `/onboarding` pour configurer ton profil" |
| 0 leads dans le CRM | "Lance `/prospect` pour trouver tes premiers leads" |
| Leads sans icebreaker | "Lance `/icebreaker` pour generer des messages d'approche" |
| Google Ads non connecte | "Lance `/google-ads-setup` pour connecter Google Ads" |
| Meta Ads non connecte | "Lance `/meta-ads-setup` pour connecter Meta Ads" |
| Pas de campagne active | "Lance `/google-campaign` ou `/meta-campaign` pour ta premiere campagne" |
| Pas de contenu planifie | "Lance `/content-plan` pour planifier ta semaine" |
| Derniere session > 7 jours | "Lance `/weekly` pour faire ta revue hebdomadaire" |
| Leads qualifies sans suivi | "Lance `/followup` pour relancer tes leads chauds" |
| Campagne active sans visuels | "Lance `/visuel` pour creer des visuels publicitaires" |

## Regles

- TOUJOURS afficher le dashboard complet, meme si des sections sont vides
- NE PAS bloquer si un MCP optionnel ne repond pas (timeout 5s)
- TOUJOURS proposer au moins une action suggeree
- Utiliser des indicateurs visuels clairs : [OK], [A configurer], [Non connecte]
- Si c'est la premiere utilisation (tout est `[A CONFIGURER]`), rediriger vers `/onboarding`
