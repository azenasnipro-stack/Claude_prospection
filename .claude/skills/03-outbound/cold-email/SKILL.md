---
name: cold-email
description: Creer et envoyer des sequences d'emails a froid personnalises via Resend. Segmentation, A/B test de sujets, suivi des ouvertures.
trigger_keywords:
  - cold email
  - email froid
  - email prospection
  - envoyer email
  - campagne email
  - outreach email
related_skills:
  - sequence
  - icebreaker
  - crm
  - email-campaign
---

# Cold Email

Sequences d'emails a froid personnalises via Resend.

## Quand activer

- L'utilisateur tape `/cold-email`
- L'utilisateur demande d'envoyer des emails de prospection

## Pre-requis

```
1. Lire memory/identity/persona.md -> nom, entreprise, offre, ton
2. Lire memory/operational/config.md -> Base ID, Table Leads ID
3. Verifier que le MCP Resend est connecte :
   - Tenter mcp__resend__list-domains()
   - Si erreur -> "Le MCP Resend n'est pas connecte. Tu as besoin d'un domaine verifie pour envoyer des cold emails."
4. Verifier qu'il y a des leads avec email dans le CRM
```

## Workflow

### Etape 1 : Selectionner les destinataires

```
"Quels leads tu veux contacter par email ?

a) Tous les leads avec une adresse email ([X] leads)
b) Les leads prioritaires avec email (score > 70)
c) Un segment specifique (statut, secteur...)
d) Un lead specifique"
```

Filtrer via Airtable : `AND({Email} != "", {Statut} = "Nouveau")`

### Etape 2 : Choisir le type d'email

```
"Quel type d'email ?

a) Premier contact (cold outreach)
b) Relance (follow-up d'un message LinkedIn)
c) Partage de valeur (article, etude de cas, outil)
d) Invitation (webinar, demo, call)"
```

### Etape 3 : Rediger l'email

Generer l'email selon le type choisi :

**Structure cold email efficace :**
```
Sujet : [Court, personnalise, pas de spam words]
         Exemples : "{prenom} - question rapide"
                    "Idee pour {entreprise}"
                    "[Secteur] : {benefice principal}"

Corps :
1. Accroche personnalisee (1 ligne) - Reference au profil/entreprise
2. Probleme identifie (1-2 lignes) - Douleur que tu resous
3. Solution rapide (2-3 lignes) - Ce que tu proposes, preuve sociale
4. CTA clair (1 ligne) - Une seule action demandee

Signature : {nom}, {entreprise}
```

**Limites :**
- Sujet : max 50 caracteres
- Corps : max 150 mots
- UN SEUL CTA par email
- Pas de pieces jointes au premier email
- Pas de HTML lourd (texte simple prefere)

### Etape 4 : A/B Test des sujets

```
"Je te propose 3 variantes de sujet :

A) "{prenom} - question rapide sur {secteur}"
B) "Idee pour {entreprise}"
C) "[Resultat concret] pour les {titre_poste}s"

Tu veux :
a) Tester les 3 (split en 3 groupes egaux)
b) En choisir un seul
c) Proposer ton propre sujet"
```

### Etape 5 : Valider et previsualiser

```
"Voici l'email qui sera envoye :

DE : {nom} <{email_expediteur}>
A : {prenom} {nom_lead} <{email_lead}>
SUJET : {sujet_personnalise}

---
{corps_personnalise_pour_ce_lead}
---

[X] emails seront envoyes.

IMPORTANT : Les cold emails sont soumis au RGPD.
- Assure-toi d'avoir une base legale (interet legitime)
- Inclus un moyen de se desinscrire
- N'envoie pas plus de 50 emails/jour pour eviter le spam

Tu confirmes l'envoi ?"
```

### Etape 6 : Envoyer via Resend

```
Pour chaque lead :
  mcp__resend__send-email(
    from: "{nom} <{email_expediteur}>",
    to: [email_lead],
    subject: sujet_personnalise,
    text: corps_personnalise
  )
```

**Espacer les envois** : max 10 par minute pour eviter les flags spam.

### Etape 7 : Logger dans le CRM

```
Pour chaque lead envoye :
  mcp__airtable__update_records(
    fields: {
      "Statut": "Contacte",
      "Dernier contact": date_du_jour,
      "Notes": notes_existantes + "\n[date] Email envoye - Sujet: {sujet}"
    }
  )
```

### Etape 8 : Rapport

```
"Campagne email envoyee !

- [X] emails envoyes
- Sujet(s) utilise(s) : [sujets]
- Variante A/B : [repartition si applicable]

Pour suivre les resultats :
- /crm : voir les leads contactes
- /followup : planifier les relances
- /report : rapport detaille (ouvertures, clics)"
```

## Regles

- TOUJOURS demander confirmation avant envoi
- TOUJOURS personnaliser chaque email (pas de mass mailing identique)
- MAXIMUM 50 emails par jour (delivrabilite)
- TOUJOURS inclure un moyen de se desinscrire (RGPD)
- NE PAS envoyer d'email sans adresse email valide
- NE PAS utiliser de spam words dans le sujet (gratuit, urgent, offre limitee...)
- TOUJOURS logger l'envoi dans le CRM
- ESPACER les envois (pas tout en meme temps)
