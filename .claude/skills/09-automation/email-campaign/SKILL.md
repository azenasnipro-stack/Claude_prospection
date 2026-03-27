---
name: email-campaign
description: Configurer et envoyer des campagnes email via Resend. Newsletters, broadcasts, sequences automatisees.
trigger_keywords:
  - email campaign
  - campagne email
  - newsletter
  - broadcast
  - envoyer email
  - email masse
related_skills:
  - workflow
  - trigger
  - cold-email
  - crm
  - resend
---

# Email Campaign - Campagnes email via Resend

Configurer et envoyer des campagnes email (newsletters, broadcasts, sequences).

## Quand activer

- L'utilisateur tape `/email-campaign`
- L'utilisateur veut envoyer une campagne email

## Pre-requis

```
1. Verifier Resend connecte :
   mcp__resend__list-domains()
   Si erreur -> "Resend n'est pas connecte. Verifie ta configuration MCP."

2. Verifier qu'un domaine est configure et verifie
   Si aucun domaine verifie -> "Configure d'abord un domaine dans Resend."

3. Lire memory/identity/brand.md -> ton, style pour le contenu email
4. Lire memory/operational/config.md -> references
```

## Workflow

### Etape 1 : Type de campagne

```
"Quel type d'email tu veux envoyer ?

a) Broadcast / Newsletter : un email a toute ta liste (ou un segment)
b) Email transactionnel : un email unique a une personne
c) Sequence : serie d'emails automatises (J0, J+3, J+7)
d) Notification : alerte ou mise a jour"
```

### Etape 2 : Destinataires

**Broadcast :**
```
"A qui tu veux envoyer ?

a) Toute la liste de contacts Resend
b) Un segment specifique
c) Les leads Airtable d'un statut particulier (ex: tous les 'Interesse')
d) Une liste d'emails que tu me donnes"
```

Si option c) :
```
Recuperer les emails depuis Airtable :
mcp__airtable__search_records(baseId, tableLeadsId, filterByFormula="Statut='Interesse'")
Extraire les emails valides.

"[X] destinataires trouves avec le statut 'Interesse'.
Emails : [liste]

On continue avec ces destinataires ?"
```

### Etape 3 : Contenu de l'email

```
"Quel est le contenu ?

a) Je veux l'ecrire moi-meme
b) Aide-moi a l'ecrire (je te donne le sujet et tu rediges)
c) Utiliser un template existant"
```

Si option b) :
```
"Quel est le sujet/objectif de cet email ?
Exemple : 'Annoncer une nouvelle fonctionnalite', 'Partager un cas client',
          'Offre promotionnelle', 'Contenu educatif'"

Generer l'email :
- Objet accrocheur (< 60 caracteres)
- Preheader (< 100 caracteres)
- Corps : intro (2 lignes) → contenu principal → CTA clair
- Ton adapte a brand.md
- HTML simple et responsive

"Voici l'email :

Objet : [objet]
Preheader : [preheader]

---
[Corps de l'email en texte]
---

Ca te convient ? (oui / modifier)"
```

### Etape 4 : Configuration d'envoi

```
"Configuration :

De : [nom] <[email]@[domaine]>
A : [X] destinataires
Objet : [objet]

Quand envoyer ?
a) Maintenant
b) Programmer un envoi (donne-moi la date et l'heure)

Confirme l'envoi ?"
```

### Etape 5 : Envoi

```
Pour un email unique :
mcp__resend__send-email(
  from: "[email]",
  to: "[destinataire]",
  subject: "[objet]",
  html: "[contenu HTML]"
)

Pour un broadcast :
mcp__resend__create-broadcast(
  name: "[nom campagne]",
  from: "[email]",
  subject: "[objet]",
  html: "[contenu HTML]"
)
mcp__resend__send-broadcast(broadcastId)

Pour un envoi en masse (liste d'emails) :
mcp__resend__send-batch-emails(emails: [...])

"Email(s) envoye(s) !

Destinataires : [X]
Objet : [objet]

Suivi :
- Les stats d'ouverture et de clic seront disponibles dans quelques heures
- Lance /report pour voir les resultats email dans le rapport global"
```

### Etape 6 : Suite

```
"Campagne envoyee !

Prochaines etapes :
- /workflow : automatiser des emails de suivi
- /trigger : configurer des envois automatiques
- /report : voir les performances email
- /email-campaign : envoyer une autre campagne"
```

## Regles

- TOUJOURS montrer le contenu de l'email avant envoi
- TOUJOURS demander confirmation avant l'envoi
- TOUJOURS verifier que le domaine est verifie dans Resend
- NE PAS envoyer sans confirmation explicite de l'utilisateur
- Maximum 100 destinataires par envoi batch (limitation Resend)
- Adapter le ton de l'email a brand.md
- Inclure un lien de desinscription dans les broadcasts
