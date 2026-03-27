---
name: workflow
description: Creer des workflows n8n pour automatiser le marketing. Lead nurturing, alertes, syncs entre outils.
trigger_keywords:
  - workflow
  - workflow n8n
  - automatisation
  - automation
  - creer workflow
  - automatiser
related_skills:
  - trigger
  - email-campaign
  - crm
  - meta-campaign
---

# Workflow Create - Automatisation n8n

Creer des workflows n8n pour automatiser les taches marketing repetitives.

## Quand activer

- L'utilisateur tape `/workflow`
- L'utilisateur veut automatiser une tache marketing

## Pre-requis

```
1. Verifier n8n connecte :
   mcp__n8n-mcp__n8n_health_check()
   Si erreur -> "n8n n'est pas connecte. Verifie ta configuration MCP."

2. Lire memory/operational/config.md -> IDs Airtable, references API
```

## Workflow

### Etape 1 : Choix du workflow

```
"Quel workflow tu veux creer ?

WORKFLOWS PRE-DEFINIS :
a) Lead Nurturing : quand un lead passe a 'Interesse', envoyer un email de suivi
b) Alerte Lead Chaud : notification quand un lead atteint un score > 80
c) Sync CRM : synchroniser les leads Airtable avec un autre outil
d) Rapport Auto : envoyer un rapport hebdomadaire par email
e) Rafraichir Creatives : alerte quand la frequence Meta > 3
f) Budget Alert : alerte quand le budget pub depasse un seuil

CUSTOM :
g) Decris ton workflow et je le cree"
```

### Etape 2 : Configuration

Pour chaque workflow pre-defini, poser les questions specifiques :

**Lead Nurturing :**
```
"Configuration du Lead Nurturing :
1. Quel declencheur ? (changement de statut dans Airtable)
2. Quel email envoyer ? (template ou texte libre)
3. Delai avant envoi ? (immediat, 1h, 24h)
4. Email d'expediteur ? (via Resend)"
```

**Alerte Lead Chaud :**
```
"Configuration de l'alerte :
1. Seuil de score ? (defaut : 80)
2. Ou envoyer l'alerte ? (email, Slack, notification)
3. Frequence ? (temps reel, digest quotidien)"
```

**Custom :**
```
"Decris ce que tu veux automatiser en langage naturel.

Exemple : 'Quand un nouveau lead est ajoute dans Airtable avec le statut Nouveau,
attendre 2 heures, puis envoyer un email de bienvenue via Resend,
et me notifier par email.'"
```

### Etape 3 : Architecture du workflow

```
"Voici l'architecture du workflow :

NOM : [nom du workflow]

DECLENCHEUR :
→ [trigger : webhook / schedule / Airtable change / etc.]

ETAPES :
1. [Etape 1 : description]
2. [Etape 2 : description]
3. [Etape 3 : description]

SORTIE :
→ [action finale : email / notification / MAJ CRM]

Ca te convient ? (oui / modifier)"
```

### Etape 4 : Creation

```
1. Creer le workflow :
   mcp__n8n-mcp__n8n_create_workflow(
     name: "[nom]",
     nodes: [...],
     connections: [...]
   )

2. Valider la structure :
   mcp__n8n-mcp__n8n_validate_workflow(workflowId)

3. Tester :
   mcp__n8n-mcp__n8n_test_workflow(workflowId)

"Workflow cree et teste !

Nom : [nom]
ID : [id]
Statut : [actif/inactif]
Declencheur : [trigger]

Tu veux :
a) Activer le workflow (il tournera en continu)
b) Le tester encore une fois
c) Le modifier
d) Creer un autre workflow"
```

### Etape 5 : Suite

```
"Workflow pret !

Autres automations possibles :
- /email-campaign : configurer une campagne email
- /trigger : configurer des triggers automatises
- /workflow : creer un autre workflow"
```

## Regles

- TOUJOURS valider le workflow apres creation
- TOUJOURS tester avant d'activer
- TOUJOURS montrer l'architecture avant de creer
- NE PAS activer un workflow sans confirmation de l'utilisateur
- Garder les workflows simples (max 5-7 nœuds)
- Documenter chaque workflow dans memory/operational/config.md
