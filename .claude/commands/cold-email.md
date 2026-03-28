---
description: Envoyer des cold emails personnalises via Gmail (gws). Genere le message, personnalise par lead, envoie via Gmail, et track dans le CRM Airtable.
---
# Cold Email - Prospection par email via Gmail

Envoie des emails de prospection personnalises via Gmail en utilisant gws (Google Workspace CLI).

## Quand activer

- L'utilisateur tape `/cold-email`
- L'utilisateur veut envoyer des emails de prospection
- L'utilisateur veut faire du cold emailing

## Pre-requis

```
1. Lire memory/identity/persona.md -> prenom, entreprise, lien
2. Lire memory/identity/icp.md -> cible, problemes
3. Lire memory/identity/offer.md -> offre, benefice
4. Lire memory/operational/config.md -> Base ID Airtable, Table Contacts ID

5. Verifier gws : tenter un appel gws basique
   Si pas configure -> "Configure gws d'abord :
   1. npm install -g @anthropic-ai/gws-cli
   2. gws auth login
   3. Relance Claude Code puis retape /cold-email"

6. Verifier que des leads ont un email dans le CRM :
   mcp__airtable__search_records(baseId, tableContactsId, filterByFormula: "NOT({Email} = '')")
   Si 0 resultats -> "Aucun lead avec email dans ton CRM. Utilise /enrich pour recuperer les emails."
```

## Workflow

### Etape 1 : Choisir les destinataires

```
"On va envoyer des cold emails.

Qui tu veux contacter ?
a) Tous les leads avec email au statut 'Nouveau' ([X] leads)
b) Les leads d'une recherche specifique (donne-moi les criteres)
c) Un lead specifique (donne-moi le nom)
d) Importer une liste d'emails (copie-colle)"
```

### Etape 2 : Choisir ou creer le template

```
"Quel type d'email ?

a) Premier contact (cold) - Presentation + valeur + question ouverte
b) Suivi post-LinkedIn - 'On s'est connectes sur LinkedIn...'
c) Partage de valeur - Envoyer un contenu utile (article, etude de cas)
d) Invitation evenement - Webinar, demo, appel
e) Custom (ecris ton email, je le personalise pour chaque lead)"
```

### Etape 3 : Generer le template

Generer un email base sur les best practices mondiales de cold emailing :

```
Structure optimale d'un cold email :
1. Objet : 3-7 mots, personnalise, pas de spam words
   Ex: "{prenom}, question rapide sur [sujet]"
   Ex: "Idee pour [entreprise]"

2. Ouverture (1 ligne) : Reference personnalisee au lead
   - Post LinkedIn recent
   - Actualite de l'entreprise
   - Connexion commune
   - Changement de poste

3. Corps (2-3 lignes max) : Proposition de valeur claire
   - Probleme que tu resous
   - Resultat concret (chiffre si possible)
   - Preuve sociale courte (optionnel)

4. CTA (1 ligne) : Question ouverte, pas de lien calendly direct
   Ex: "Est-ce que c'est un sujet pour toi en ce moment ?"
   Ex: "Ca vaut le coup d'en discuter 15 min ?"

5. Signature : Prenom, entreprise, lien (pas de logo, pas de banniere)

Total : 50-125 mots max. Mobile-first.
```

Montrer le template :
```
"Voici le template :

Objet : [objet]

---
[email complet]
---

Variables : {prenom}, {entreprise}, {titre}, {accroche}

Ce template sera personnalise pour chaque lead.
Ca te convient ? (oui / modifier)"
```

### Etape 4 : Personnaliser et previsualiser

Pour chaque lead, personnaliser le template :

```
"Voici les [X] emails prets a envoyer :

1. [Nom] ([Entreprise]) - [Email]
   Objet : [objet personnalise]
   Apercu : [premieres lignes...]

2. [Nom] ([Entreprise]) - [Email]
   Objet : [objet personnalise]
   Apercu : [premieres lignes...]

[...]

Tu veux :
a) Voir un email en entier avant d'envoyer
b) Tout valider et envoyer
c) Retirer certains leads de la liste
d) Modifier le template"
```

REGLE : Si plus de 5 emails, TOUJOURS montrer un apercu avant envoi.

### Etape 5 : Envoi

```
1. Verifier les limites Gmail :
   - Gmail gratuit : max 100 emails/jour
   - Google Workspace : max 1500 emails/jour
   - Si la liste depasse la limite -> decouper en batches quotidiens

2. Pour chaque email :
   a. Personnaliser le template avec les variables du lead
   b. Envoyer via gws :
      mcp__gws__gmail_send(to=email, subject=objet, body=corps)
   c. Mettre a jour le CRM :
      mcp__airtable__update_records(baseId, tableContactsId, records: [{
        id: recordId,
        fields: {
          "Statut": "Contacte",
          "Dernier contact": date_jour,
          "Prochaine action": "Relance J+3",
          "Notes": "Cold email envoye le [date] - Objet: [objet]"
        }
      }])
   d. Espacer les envois (2-5 secondes entre chaque email)

3. Afficher la progression :
   "Envoi en cours... [X]/[TOTAL]
   - [Nom] ([Entreprise]) : Envoye
   - [Nom] ([Entreprise]) : En cours..."
```

### Etape 6 : Resume

```
"=== COLD EMAIL TERMINE ===

Emails envoyes : [X]/[TOTAL]
Echecs : [X] (si applicable)

Les leads ont ete mis a jour dans le CRM :
- Statut : Contacte
- Prochaine action : Relance J+3

Tu veux :
a) Planifier la relance J+3 (/followup)
b) Creer une sequence complete (/sequence)
c) Voir le CRM (/crm)
d) Envoyer a d'autres leads (/cold-email)"
```

## Best practices integrees

- **Objet** : 3-7 mots, personnalise, pas de majuscules ni de ponctuation excessive
- **Corps** : 50-125 mots max, mobile-first, pas de HTML complexe
- **CTA** : Question ouverte > lien calendly (le lien vient dans la reponse)
- **Timing** : Mardi-jeudi matin (9h-11h) est optimal
- **Frequence** : Max 100/jour (Gmail) ou 1500/jour (Workspace)
- **Pas de spam words** : eviter "gratuit", "offre limitee", "urgent", "garanti"
- **Signature** : minimaliste, pas de banniere HTML
- **Relance** : J+3 (premier suivi), J+7 (deuxieme), J+14 (dernier)

## Regles

- TOUJOURS personnaliser chaque email (pas de mass mailing identique)
- TOUJOURS montrer un apercu avant envoi si plus de 5 emails
- TOUJOURS mettre a jour le CRM apres chaque envoi
- TOUJOURS respecter les limites Gmail (100/jour gratuit, 1500/jour Workspace)
- TOUJOURS espacer les envois (2-5 secondes entre chaque)
- TOUJOURS proposer la relance apres l'envoi
- NE PAS envoyer sans confirmation de l'utilisateur
- NE PAS envoyer a des leads sans email valide
- NE PAS utiliser de spam words dans l'objet ou le corps
- NE PAS depasser 125 mots par email
