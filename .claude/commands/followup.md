---
description: Relances intelligentes basées sur le statut des leads, l'historique des échanges, et les sequences actives. Génère le bon message au bon moment.
---
# Follow-up Intelligent

Génère des relances personnalisées basées sur le contexte de chaque lead.

## Quand activer

- L'utilisateur tape `/followup`
- L'utilisateur demande de relancer des leads

## Prérequis

```
1. Lire memory/identity/persona.md -> ton, offre
2. Lire memory/operational/config.md -> Base ID, Table Contacts ID
3. Lire memory/operational/sequences.md -> sequences actives
```

## Workflow

### Étape 1 : Identifier les leads à relancer

Récupérer les leads qui nécessitent une relance :

```
Critères de relance :
1. Statut = "Contacté" ET Dernier contact > 3 jours
2. Statut = "Répondu" ET Dernier contact > 5 jours
3. Statut = "RDV" ET Dernier contact > 7 jours
```

```
mcp__airtable__list_records(
  baseId, tableId,
  filterByFormula=AND(
    OR({Statut} = "Contacté", {Statut} = "Répondu", {Statut} = "RDV"),
    IS_BEFORE({Dernier contact}, DATEADD(TODAY(), -3, 'days'))
  ),
  sort=[{field: "Score ICP", direction: "desc"}]
)
```

### Étape 2 : Afficher les leads à relancer

```
"J'ai identifié [X] leads à relancer :

PRIORITÉ HAUTE (Répondus/RDV, > 5 jours) :
| Nom | Statut | Dernier contact | Score | Action suggérée |
|-----|--------|----------------|-------|-----------------|
| ... | Répondu | il y a 7j | 85 | Relance valeur |
| ... | RDV | il y a 6j | 78 | Proposition RDV |

PRIORITÉ NORMALE (Contactés, > 3 jours) :
| Nom | Statut | Dernier contact | Score | Action suggérée |
|-----|--------|----------------|-------|-----------------|
| ... | Contacté | il y a 5j | 72 | Relance douce |
| ... | Contacté | il y a 4j | 65 | Relance question |

Tu veux :
a) Générer les relances pour tous
b) Juste les prioritaires
c) Choisir des leads spécifiques"
```

### Étape 3 : Générer les messages de relance

Adapter le message selon le statut et l'historique :

**Lead "Contacté" (pas de réponse au 1er message) :**
```
"Salut {prenom},

[Référence au message précédent - 1 phrase].

[Nouvel angle/question différente du premier message].

[CTA léger]"

~40-60 mots max
```

**Lead "Répondu" (a répondu positivement) :**
```
"Salut {prenom},

[Référence à sa réponse positive].

[Prochaine étape concrète : démo, call, lien].

[CTA direct mais pas pressant]"

~30-50 mots max
```

**Lead "RDV" (rendez-vous planifié ou intérêt fort) :**
```
"Salut {prenom},

[Référence au dernier échange].

[Proposition de valeur rappelée].

[CTA très concret avec lien Cal.com si configuré :
 'Voici mon lien pour bloquer 15 min : https://cal.com/$CAL_USERNAME/$CAL_EVENT_SLUG'
 OU si Cal.com non configuré :
 'Tu es dispo mardi ou jeudi pour 15 min ?']"

~30-40 mots max
```

### Étape 4 : Valider

```
"Voici les relances générées :

LEAD 1 : {nom} ({statut}, dernier contact il y a {X} jours)
---
{message_de_relance}
---

LEAD 2 : {nom} ...
---
{message_de_relance}
---

Tu valides ? Tu veux modifier un message ?"
```

### Étape 5 : Stocker et mettre à jour le CRM

```
Pour chaque lead relance :
  mcp__airtable__update_records(
    fields: {
      "Dernier contact": date_du_jour,
      "Notes": notes_existantes + "\n[date] Relance envoyée : [résumé du message]"
    }
  )
```

### Étape 6 : Rapport

```
"[X] relances générées et stockées !

Résumé :
- [N] relances prioritaires (Répondus/RDV)
- [N] relances standard (Contactés)

Les messages sont dans les Notes de chaque lead.
Copie-les directement dans LinkedIn ou envoie-les via /cold-email.

Prochaines étapes :
- /crm : voir les leads mis à jour
- /sequence : créer une séquence automatique
- /report : voir les stats de conversion"
```

## Types de relances

| Situation | Ton | Contenu | CTA |
|-----------|-----|---------|-----|
| Pas de réponse (J+3) | Doux | Nouvelle question | Question ouverte |
| Pas de réponse (J+7) | Valeur | Partage contenu/insight | "Ça pourrait t'intéresser" |
| Pas de réponse (J+14) | Léger | Dernier essai | "Si c'est pas le moment, pas de souci" |
| Réponse positive sans suite | Direct | Prochaine étape | Proposition de call |
| Réponse "plus tard" | Patient | Valeur ajoutée | "Je reviens vers toi dans X semaines" |
| Réponse négative polie | Respectueux | Remerciement | Laisser la porte ouverte |

## Cal.com (si configuré)

Si `CAL_API_KEY` et `CAL_USERNAME` sont définis dans les variables d'environnement :
- Utiliser le lien `https://cal.com/$CAL_USERNAME/$CAL_EVENT_SLUG` dans les CTA de type RDV
- Pour les leads "RDV" et "Répondu" avec réponse positive : toujours inclure le lien de booking
- Pour les leads "Contacté" : ne PAS inclure le lien (trop tôt, rester sur une question ouverte)

Si Cal.com non configuré : continuer avec les propositions manuelles de dates.

## Règles

- JAMAIS relancer avant 3 jours (patience)
- TOUJOURS varier l'angle entre les relances
- TOUJOURS apporter de la valeur (pas juste "tu as vu mon message ?")
- MAXIMUM 4 relances au total (après = spam)
- Si réponse négative -> marquer "Perdu" et ARRÊTER
- TOUJOURS logger la relance dans les Notes du CRM
- Adapter le ton au statut (plus direct pour les RDV, plus doux pour les Contactés)
