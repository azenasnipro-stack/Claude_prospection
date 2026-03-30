---
description: Relances intelligentes basées sur le statut des leads, l'historique des échanges, et les sequences actives. Généré le bon message au bon moment.
---
# Follow-up Intelligent

Généré des relances personnalisées basées sur le contexte de chaque lead.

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

### Étape 1 : Identifier les leads a relancer

Récupérer les leads qui necessitent une relance :

```
Criteres de relance :
1. Statut = "Contacté" ET Dernier contact > 3 jours
2. Statut = "Repondu" ET Dernier contact > 5 jours
3. Statut = "RDV" ET Dernier contact > 7 jours
```

```
mcp__airtable__list_records(
  baseId, tableId,
  filterByFormula=AND(
    OR({Statut} = "Contacté", {Statut} = "Repondu", {Statut} = "RDV"),
    IS_BEFORE({Dernier contact}, DATEADD(TODAY(), -3, 'days'))
  ),
  sort=[{field: "Score ICP", direction: "desc"}]
)
```

### Étape 2 : Afficher les leads a relancer

```
"J'ai identifie [X] leads a relancer :

PRIORITE HAUTE (Repondus/RDV, > 5 jours) :
| Nom | Statut | Dernier contact | Score | Action suggeree |
|-----|--------|----------------|-------|-----------------|
| ... | Repondu | il y a 7j | 85 | Relance valeur |
| ... | RDV | il y a 6j | 78 | Proposition RDV |

PRIORITE NORMALE (Contactes, > 3 jours) :
| Nom | Statut | Dernier contact | Score | Action suggeree |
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

[Nouvel angle/question differente du premier message].

[CTA leger]"

~40-60 mots max
```

**Lead "Repondu" (a repondu positivement) :**
```
"Salut {prenom},

[Référence a sa réponse positive].

[Prochaine etape concrete : démo, call, lien].

[CTA direct mais pas pressant]"

~30-50 mots max
```

**Lead "RDV" (rendez-vous planifie ou intérêt fort) :**
```
"Salut {prenom},

[Référence au dernier echange].

[Proposition de valeur rappelee].

[CTA tres concret : 'Tu es dispo mardi ou jeudi pour 15 min ?']"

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

### Étape 5 : Stocker et mettre a jour le CRM

```
Pour chaque lead relance :
  mcp__airtable__update_records(
    fields: {
      "Dernier contact": date_du_jour,
      "Notes": notes_existantes + "\n[date] Relance envoyee : [résumé du message]"
    }
  )
```

### Étape 6 : Rapport

```
"[X] relances générées et stockees !

Résumé :
- [N] relances prioritaires (Repondus/RDV)
- [N] relances standard (Contactes)

Les messages sont dans les Notes de chaque lead.
Copie-les directement dans LinkedIn ou envoie-les via /cold-email.

Prochaines étapes :
- /crm : voir les leads mis a jour
- /sequence : créer une sequence automatique
- /report : voir les stats de conversion"
```

## Types de relances

| Situation | Ton | Contenu | CTA |
|-----------|-----|---------|-----|
| Pas de réponse (J+3) | Doux | Nouvelle question | Question ouverte |
| Pas de réponse (J+7) | Valeur | Partage contenu/insight | "Ça pourrait t'interesser" |
| Pas de réponse (J+14) | Leger | Dernier essai | "Si c'est pas le moment, pas de souci" |
| Réponse positive sans suite | Direct | Prochaine etape | Proposition de call |
| Réponse "plus tard" | Patient | Valeur ajoutee | "Je reviens vers toi dans X semaines" |
| Réponse négative polie | Respectueux | Remerciement | Laisser la porte ouverte |

## Règles

- JAMAIS relancer avant 3 jours (patience)
- TOUJOURS varier l'angle entre les relances
- TOUJOURS apporter de la valeur (pas juste "tu as vu mon message ?")
- MAXIMUM 4 relances au total (apres = spam)
- Si réponse négative -> marquer "Perdu" et ARRETER
- TOUJOURS logger la relance dans les Notes du CRM
- Adapter le ton au statut (plus direct pour les RDV, plus doux pour les Contactes)
