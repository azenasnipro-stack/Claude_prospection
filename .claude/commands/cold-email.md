---
description: Envoyer des cold emails personnalisés via Gmail (gws). Génère le message, personnalise par lead, envoie via Gmail, et track dans le CRM Airtable.
---
# Cold Email - Prospection par email via Gmail

Envoyer des emails de prospection personnalisés via Gmail en utilisant gws (Google Workspace CLI).

## Quand activer

- L'utilisateur tape `/cold-email`
- L'utilisateur veut envoyer des emails de prospection
- L'utilisateur veut faire du cold emailing

## Prérequis

```
1. Lire memory/identity/persona.md -> prenom, entreprise, lien
2. Lire memory/identity/persona.md (section Client Idéal) -> cible, problèmes
3. Lire memory/identity/offer.md -> offre, bénéfice
4. Lire memory/operational/config.md -> Base ID Airtable, Table Contacts ID

5. Vérifier gws : tenter un appel gws basique
   Si pas configuré -> "Configure gws d'abord :
   1. npm install -g @anthropic-ai/gws-cli
   2. gws auth login
   3. Relance Claude Code puis retape /cold-email"

6. Vérifier que des leads ont un email dans le CRM :
   mcp__airtable__search_records(baseId, tableContactsId, filterByFormula: "NOT({Email} = '')")
   Si 0 résultats -> "Aucun lead avec email dans ton CRM. Utilise /enrich pour récupérer les emails."
```

## Workflow

### Étape 1 : Choisir les destinataires

```
"On va envoyer des cold emails.

Qui tu veux contacter ?
a) Tous les leads avec email au statut 'Nouveau' ([X] leads)
b) Les leads d'une recherche spécifique (donne-moi les critères)
c) Un lead spécifique (donne-moi le nom)
d) Importer une liste d'emails (copie-colle)"
```

### Étape 2 : Choisir ou créer le template

```
"Quel type d'email ?

a) Premier contact (cold) - Présentation + valeur + question ouverte
b) Suivi post-LinkedIn - 'On s'est connectés sur LinkedIn...'
c) Partage de valeur - Envoyer un contenu utile (article, étude de cas)
d) Invitation événement - Webinar, démo, appel
e) Custom (écris ton email, je le personnalise pour chaque lead)"
```

### Étape 3 : Générer le template

Générer un email basé sur les best practices mondiales de cold emailing :

```
Structure optimale d'un cold email :
1. Objet : 3-7 mots, personnalisé, pas de spam words
   Ex: "{prenom}, question rapide sur [sujet]"
   Ex: "Idée pour [entreprise]"

2. Ouverture (1 ligne) : Référence personnalisée au lead
   - Post LinkedIn récent
   - Actualité de l'entreprise
   - Connexion commune
   - Changement de poste

3. Corps (2-3 lignes max) : Proposition de valeur claire
   - Problème que tu résous
   - Résultat concret (chiffre si possible)
   - Preuve sociale courte (optionnel)

4. CTA (1 ligne) : Question ouverte, pas de lien calendly direct
   Ex: "Est-ce que c'est un sujet pour toi en ce moment ?"
   Ex: "Ça vaut le coup d'en discuter 15 min ?"

5. Signature : Prenom, entreprise, lien (pas de logo, pas de bannière)

6. Lien de désinscription (obligatoire) :
   Ajouter en fin d'email : "PS: Si ce type de message ne t'intéresse pas, dis-le moi et je ne te recontacterai plus."
   Alternative : "Réponds STOP pour ne plus recevoir mes emails."

Total : 50-125 mots max (hors désinscription). Mobile-first.
```

Montrer le template :
```
"Voici le template :

Objet : [objet]

---
[email complet]
---

Variables : {prenom}, {entreprise}, {titre}, {accroche}

Ce template sera personnalisé pour chaque lead.
Ça te convient ? (oui / modifier)"
```

### Étape 4 : Personnaliser et prévisualiser

Pour chaque lead, personnaliser le template :

```
"Voici les [X] emails prêts à envoyer :

1. [Nom] ([Entreprise]) - [Email]
   Objet : [objet personnalisé]
   Aperçu : [premières lignes...]

2. [Nom] ([Entreprise]) - [Email]
   Objet : [objet personnalisé]
   Aperçu : [premières lignes...]

[...]

Tu veux :
a) Voir un email en entier avant d'envoyer
b) Tout valider et envoyer
c) Retirer certains leads de la liste
d) Modifier le template"
```

RÈGLE : Si plus de 5 emails, TOUJOURS montrer un aperçu avant envoi.

### Étape 5 : Envoi

```
1. Vérifier les limites Gmail :
   - Gmail gratuit : max 100 emails/jour
   - Google Workspace : max 1500 emails/jour
   - Si la liste dépasse la limite -> découper en batches quotidiens

2. Pour chaque email :
   a. Personnaliser le template avec les variables du lead
   b. Envoyer via gws :
      mcp__gws__gmail_send(to=email, subject=objet, body=corps)
   c. Mettre à jour le CRM :
      mcp__airtable__update_records(baseId, tableContactsId, records: [{
        id: recordId,
        fields: {
          "Statut": "Contacté",
          "Dernier contact": date_jour,
          "Prochaine action": "Relance J+3",
          "Notes": "Cold email envoyé le [date] - Objet: [objet]"
        }
      }])
   d. Espacer les envois (2-5 secondes entre chaque email)

3. Afficher la progression :
   "Envoi en cours... [X]/[TOTAL]
   - [Nom] ([Entreprise]) : Envoyé
   - [Nom] ([Entreprise]) : En cours..."
```

### Étape 6 : Résumé

```
"=== COLD EMAIL TERMINÉ ===

Emails envoyés : [X]/[TOTAL]
Échecs : [X] (si applicable)

Les leads ont été mis à jour dans le CRM :
- Statut : Contacté
- Prochaine action : Relance J+3

Tu veux :
a) Planifier la relance J+3 (/followup)
b) Créer une séquence complète (/sequence)
c) Voir le CRM (/crm)
d) Envoyer à d'autres leads (/cold-email)"
```

## Best practices intégrées

- **Objet** : 3-7 mots, personnalisé, pas de majuscules ni de ponctuation excessive
- **Corps** : 50-125 mots max, mobile-first, pas de HTML complexe
- **CTA** : Question ouverte > lien calendly (le lien vient dans la réponse)
- **Timing** : Mardi-jeudi matin (9h-11h) est optimal
- **Fréquence** : Max 100/jour (Gmail) ou 1500/jour (Workspace)
- **Pas de spam words** : éviter "gratuit", "offre limitée", "urgent", "garanti"
- **Signature** : minimaliste, pas de bannière HTML
- **Relance** : J+3 (premier suivi), J+7 (deuxième), J+14 (dernier)

## Règles

- TOUJOURS personnaliser chaque email (pas de mass mailing identique)
- TOUJOURS montrer un aperçu avant envoi si plus de 5 emails
- TOUJOURS mettre à jour le CRM après chaque envoi
- TOUJOURS respecter les limites Gmail (100/jour gratuit, 1500/jour Workspace)
- TOUJOURS espacer les envois (2-5 secondes entre chaque)
- TOUJOURS proposer la relance après l'envoi
- NE PAS envoyer sans confirmation de l'utilisateur
- NE PAS envoyer à des leads sans email valide
- NE PAS utiliser de spam words dans l'objet ou le corps
- NE PAS dépasser 125 mots par email
- TOUJOURS inclure un lien de désinscription en fin d'email (obligatoire légalement)
