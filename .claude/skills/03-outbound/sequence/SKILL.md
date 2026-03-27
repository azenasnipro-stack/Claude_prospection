---
name: sequence
description: Designer des sequences multi-touch pour la prospection. Message initial + relances espacees avec logique conditionnelle selon les reponses.
trigger_keywords:
  - sequence
  - relance
  - multi-touch
  - suivi
  - follow-up sequence
  - drip
  - enchainement messages
related_skills:
  - icebreaker
  - followup
  - crm
  - cold-email
---

# Sequences Multi-Touch

Designer des sequences de messages avec relances automatiques.

## Quand activer

- L'utilisateur tape `/sequence`
- L'utilisateur demande de creer une sequence de relances

## Pre-requis

```
1. Lire memory/identity/persona.md -> ton, offre, lien
2. Lire memory/operational/config.md -> template icebreaker, Base ID
3. Lire memory/operational/sequences.md -> sequences existantes
```

## Workflow

### Etape 1 : Definir la sequence

```
"On va creer une sequence de messages. Quelques questions :

1. C'est pour quel canal ?
   a) LinkedIn (messages directs)
   b) Email
   c) Les deux (multicanal)

2. Combien de touches tu veux ?
   Recommande : 3-4 messages espaces de 3-5 jours
   a) 3 messages (light)
   b) 4 messages (standard)
   c) 5+ messages (persistent)

3. C'est pour quel type de leads ?
   a) Leads froids (jamais contactes)
   b) Leads tiedes (ont deja interagi)
   c) Leads post-evenement (webinar, salon...)
   d) Autre (decris)"
```

### Etape 2 : Construire la sequence

Selon les reponses, generer la structure :

**Sequence standard LinkedIn (4 touches) :**

```
JOUR 0 - Message 1 : Icebreaker
- Utiliser le template icebreaker configure
- Objectif : ouvrir la conversation
- Ton : [selon persona.md]

JOUR 3 - Message 2 : Relance douce
- "Salut {prenom}, je me permets de revenir vers toi.
  [Reference au message 1].
  [Question alternative ou reformulee]"
- Objectif : obtenir une reponse
- Si reponse positive -> sortir de la sequence

JOUR 7 - Message 3 : Valeur ajoutee
- "[Partager un contenu, une etude de cas, un insight]
  pertinent pour [secteur/problematique du lead].
  [Question ouverte liee au contenu]"
- Objectif : apporter de la valeur
- Si reponse -> sortir de la sequence

JOUR 14 - Message 4 : Dernier essai
- "Salut {prenom}, je comprends que tu es occupe.
  [Resume ultra-court de la proposition de valeur].
  Si c'est pas le bon moment, pas de souci.
  [CTA leger : 'dis-moi si ca peut t'interesser un jour']"
- Objectif : derniere tentative avant cloture
```

### Etape 3 : Personnaliser les messages

Pour chaque message de la sequence :

```
"Voici le message [N] de la sequence :

---
[Message genere]
---

Spacing : J+[X] apres le message precedent

Ca te convient ? Tu veux modifier ?
a) C'est bon, passons au suivant
b) Change le ton
c) Change le contenu
d) Change le spacing"
```

### Etape 4 : Valider la sequence complete

```
"Voici ta sequence complete :

SEQUENCE : [Nom de la sequence]
Canal : [LinkedIn / Email / Multicanal]
Cible : [Type de leads]
Duree totale : [X] jours

| # | Jour | Type | Objectif | Longueur |
|---|------|------|----------|----------|
| 1 | J0   | Icebreaker | Ouvrir | ~80 mots |
| 2 | J+3  | Relance | Reponse | ~50 mots |
| 3 | J+7  | Valeur | Engagement | ~70 mots |
| 4 | J+14 | Dernier essai | Cloture | ~40 mots |

LOGIQUE :
- Si reponse positive a n'importe quel message -> sortir de la sequence
- Si reponse negative -> marquer 'Perdu' dans le CRM
- Si pas de reponse apres message 4 -> marquer 'Perdu'

Tu valides cette sequence ?"
```

### Etape 5 : Sauvegarder

Stocker dans `memory/operational/sequences.md` :

```markdown
## [Nom de la sequence]
- Canal : [canal]
- Cible : [cible]
- Nombre de touches : [N]
- Duree : [X] jours
- Cree le : [date]

### Message 1 (J0) - Icebreaker
[Template du message avec variables {prenom}, {entreprise}, etc.]

### Message 2 (J+3) - Relance
[Template]

### Message 3 (J+7) - Valeur
[Template]

### Message 4 (J+14) - Dernier essai
[Template]
```

### Etape 6 : Proposer la suite

```
"Sequence sauvegardee !

Pour l'utiliser :
- /icebreaker : generer le message 1 pour tes leads
- /followup : lancer les relances selon le calendrier
- /crm : voir quels leads sont dans quelle etape

Tu veux aussi creer un workflow n8n pour automatiser les relances ?
-> /workflow"
```

## Regles

- TOUJOURS valider chaque message individuellement avec l'utilisateur
- TOUJOURS inclure une logique de sortie (reponse = sortie)
- MAXIMUM 5 touches par sequence (au-dela c'est du spam)
- ESPACEMENT minimum : 3 jours entre chaque message
- CHAQUE message doit apporter de la valeur (pas juste "tu as vu mon message ?")
- VARIER les angles entre les messages (pas la meme question 4 fois)
- Le dernier message doit TOUJOURS etre leger et respectueux
