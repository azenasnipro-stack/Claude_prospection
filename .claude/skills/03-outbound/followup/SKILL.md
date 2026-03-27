---
name: followup
description: Relances intelligentes basees sur le statut des leads, l'historique des echanges, et les sequences actives. Genere le bon message au bon moment.
trigger_keywords:
  - followup
  - relance
  - relancer
  - suivi
  - follow up
  - rappel
  - recontacter
related_skills:
  - icebreaker
  - sequence
  - crm
  - cold-email
---

# Follow-up Intelligent

Genere des relances personnalisees basees sur le contexte de chaque lead.

## Quand activer

- L'utilisateur tape `/followup`
- L'utilisateur demande de relancer des leads

## Pre-requis

```
1. Lire memory/identity/persona.md -> ton, offre
2. Lire memory/operational/config.md -> Base ID, Table Leads ID
3. Lire memory/operational/sequences.md -> sequences actives
```

## Workflow

### Etape 1 : Identifier les leads a relancer

Recuperer les leads qui necessitent une relance :

```
Criteres de relance :
1. Statut = "Contacte" ET Dernier contact > 3 jours
2. Statut = "Interesse" ET Dernier contact > 5 jours
3. Statut = "Qualifie" ET Dernier contact > 7 jours
```

```
mcp__airtable__list_records(
  baseId, tableId,
  filterByFormula=AND(
    OR({Statut} = "Contacte", {Statut} = "Interesse", {Statut} = "Qualifie"),
    IS_BEFORE({Dernier contact}, DATEADD(TODAY(), -3, 'days'))
  ),
  sort=[{field: "Score ICP", direction: "desc"}]
)
```

### Etape 2 : Afficher les leads a relancer

```
"J'ai identifie [X] leads a relancer :

PRIORITE HAUTE (Interesses/Qualifies, > 5 jours) :
| Nom | Statut | Dernier contact | Score | Action suggeree |
|-----|--------|----------------|-------|-----------------|
| ... | Interesse | il y a 7j | 85 | Relance valeur |
| ... | Qualifie | il y a 6j | 78 | Proposition RDV |

PRIORITE NORMALE (Contactes, > 3 jours) :
| Nom | Statut | Dernier contact | Score | Action suggeree |
|-----|--------|----------------|-------|-----------------|
| ... | Contacte | il y a 5j | 72 | Relance douce |
| ... | Contacte | il y a 4j | 65 | Relance question |

Tu veux :
a) Generer les relances pour tous
b) Juste les prioritaires
c) Choisir des leads specifiques"
```

### Etape 3 : Generer les messages de relance

Adapter le message selon le statut et l'historique :

**Lead "Contacte" (pas de reponse au 1er message) :**
```
"Salut {prenom},

[Reference au message precedent - 1 phrase].

[Nouvel angle/question differente du premier message].

[CTA leger]"

~40-60 mots max
```

**Lead "Interesse" (a repondu positivement) :**
```
"Salut {prenom},

[Reference a sa reponse positive].

[Prochaine etape concrete : demo, call, lien].

[CTA direct mais pas pressant]"

~30-50 mots max
```

**Lead "Qualifie" (a montre un interet fort) :**
```
"Salut {prenom},

[Reference au dernier echange].

[Proposition de valeur rappelee].

[CTA tres concret : 'Tu es dispo mardi ou jeudi pour 15 min ?']"

~30-40 mots max
```

### Etape 4 : Valider

```
"Voici les relances generees :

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

### Etape 5 : Stocker et mettre a jour le CRM

```
Pour chaque lead relance :
  mcp__airtable__update_records(
    fields: {
      "Dernier contact": date_du_jour,
      "Notes": notes_existantes + "\n[date] Relance envoyee : [resume du message]"
    }
  )
```

### Etape 6 : Rapport

```
"[X] relances generees et stockees !

Resume :
- [N] relances prioritaires (Interesses/Qualifies)
- [N] relances standard (Contactes)

Les messages sont dans les Notes de chaque lead.
Copie-les directement dans LinkedIn ou envoie-les via /cold-email.

Prochaines etapes :
- /crm : voir les leads mis a jour
- /sequence : creer une sequence automatique
- /report : voir les stats de conversion"
```

## Types de relances

| Situation | Ton | Contenu | CTA |
|-----------|-----|---------|-----|
| Pas de reponse (J+3) | Doux | Nouvelle question | Question ouverte |
| Pas de reponse (J+7) | Valeur | Partage contenu/insight | "Ca pourrait t'interesser" |
| Pas de reponse (J+14) | Leger | Dernier essai | "Si c'est pas le moment, pas de souci" |
| Reponse positive sans suite | Direct | Prochaine etape | Proposition de call |
| Reponse "plus tard" | Patient | Valeur ajoutee | "Je reviens vers toi dans X semaines" |
| Reponse negative polie | Respectueux | Remerciement | Laisser la porte ouverte |

## Regles

- JAMAIS relancer avant 3 jours (patience)
- TOUJOURS varier l'angle entre les relances
- TOUJOURS apporter de la valeur (pas juste "tu as vu mon message ?")
- MAXIMUM 4 relances au total (apres = spam)
- Si reponse negative -> marquer "Perdu" et ARRETER
- TOUJOURS logger la relance dans les Notes du CRM
- Adapter le ton au statut (plus direct pour les Qualifies, plus doux pour les Contactes)
