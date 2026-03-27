---
name: trigger
description: Configurer des triggers automatises. Lead chaud → alerte, budget depasse → pause, frequence haute → rafraichir creatives.
trigger_keywords:
  - trigger
  - declencheur
  - alerte automatique
  - notification auto
  - configurer trigger
  - automatiser alerte
related_skills:
  - workflow
  - email-campaign
  - meta-perf
  - google-perf
  - crm
---

# Trigger Setup - Declencheurs automatises

Configurer des triggers qui executent des actions automatiquement quand des conditions sont remplies.

## Quand activer

- L'utilisateur tape `/trigger`
- L'utilisateur veut configurer des alertes ou des actions automatiques

## Pre-requis

```
1. Verifier n8n connecte :
   mcp__n8n-mcp__n8n_health_check()
   Si erreur -> "n8n n'est pas connecte."

2. Lire memory/operational/config.md -> references des outils
```

## Workflow

### Etape 1 : Choix du trigger

```
"Quel trigger tu veux configurer ?

MARKETING :
a) Lead chaud : alerte quand un lead atteint un score > [seuil]
b) Lead non traite : alerte si un lead reste 'Nouveau' pendant > [X] jours
c) Nouveau lead : notification a chaque nouveau lead dans Airtable

PUBLICITES :
d) Budget depasse : alerte quand la depense pub depasse [X] EUR/jour
e) Frequence haute : alerte quand la frequence Meta > 3
f) ROAS bas : alerte quand le ROAS tombe sous [seuil]

CONTENU :
g) Rappel contenu : notification quand un contenu planifie arrive a echeance
h) Pipeline vide : alerte si aucun contenu planifie pour la semaine suivante

CUSTOM :
i) Decris ton trigger et je le configure"
```

### Etape 2 : Configuration

Pour chaque trigger, poser les questions specifiques :

```
"Configuration du trigger '[nom]' :

1. CONDITION : [quand declencher]
   Seuil : [valeur]

2. ACTION : que faire quand la condition est remplie ?
   a) Envoyer un email d'alerte
   b) Envoyer une notification
   c) Mettre a jour un enregistrement Airtable
   d) Pauser une campagne (Meta/Google)
   e) Action custom

3. FREQUENCE DE VERIFICATION :
   a) Temps reel (webhook Airtable)
   b) Toutes les heures
   c) Toutes les 6 heures
   d) Quotidien (chaque matin)

4. DESTINATAIRE : a qui envoyer l'alerte ?
   Email : [email]"
```

### Etape 3 : Architecture

```
"Voici le trigger :

NOM : [nom]
CONDITION : [description de la condition]
SEUIL : [valeur]
VERIFICATION : [frequence]
ACTION : [action a effectuer]
DESTINATAIRE : [email/notification]

Exemple de declenchement :
'Si un lead atteint un score de 85, tu recevras un email a [email]
avec le nom du lead, son entreprise, et un lien vers son profil.'

On cree ce trigger ? (oui / modifier)"
```

### Etape 4 : Creation via n8n

```
1. Creer le workflow n8n :
   mcp__n8n-mcp__n8n_create_workflow(
     name: "Trigger: [nom]",
     nodes: [
       { type: "schedule" ou "webhook", ... },  // Declencheur
       { type: "httpRequest" ou "airtable", ... },  // Verifier la condition
       { type: "if", ... },  // Condition
       { type: "resend" ou "email", ... }  // Action
     ]
   )

2. Valider :
   mcp__n8n-mcp__n8n_validate_workflow(workflowId)

3. Tester :
   mcp__n8n-mcp__n8n_test_workflow(workflowId)

4. Activer :
   (seulement apres confirmation de l'utilisateur)

"Trigger cree et actif !

Nom : [nom]
ID workflow : [id]
Verification : [frequence]
Action : [action]

Le trigger est maintenant actif. Tu recevras [action] quand [condition]."
```

### Etape 5 : Gerer les triggers existants

```
"Triggers actifs :

| # | Nom | Condition | Frequence | Statut |
|---|-----|-----------|-----------|--------|
| 1 | [nom] | [condition] | [freq] | Actif |
| 2 | [nom] | [condition] | [freq] | Actif |

Actions :
a) Creer un nouveau trigger
b) Pauser un trigger (numero)
c) Supprimer un trigger (numero)
d) Modifier un trigger (numero)"
```

## Regles

- TOUJOURS valider et tester le workflow avant de l'activer
- TOUJOURS demander confirmation avant l'activation
- TOUJOURS montrer l'architecture avant de creer
- NE PAS creer de triggers qui interrogent les APIs trop frequemment (minimum 1h pour ads)
- Documenter chaque trigger dans memory/operational/config.md
- Garder les workflows simples et fiables
- Prevoir un fallback si l'API est injoignable
