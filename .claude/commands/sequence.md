---
description: Designer des sequences multi-touch pour la prospection. Message initial + relances espacées avec logique conditionnelle selon les réponses.
---
# Sequences Multi-Touch

Designer des sequences de messages avec relances automatiques.

## Quand activer

- L'utilisateur tape `/sequence`
- L'utilisateur demande de créer une sequence de relances

## Prérequis

```
1. Lire memory/identity/persona.md -> ton, offre, lien
2. Lire memory/operational/config.md -> template icebreaker, Base ID
3. Lire memory/operational/sequences.md -> sequences existantes
```

## Workflow

### Étape 1 : Définir la sequence

```
"On va créer une sequence de messages. Quelques questions :

1. C'est pour quel canal ?
   a) LinkedIn (messages directs)
   b) Email
   c) Les deux (multicanal)

2. Combien de touches tu veux ?
   Recommandé : 3-4 messages espaces de 3-5 jours
   a) 3 messages (light)
   b) 4 messages (standard)
   c) 5+ messages (persistent)

3. C'est pour quel type de leads ?
   a) Leads froids (jamais contactes)
   b) Leads tiedes (ont déjà interagi)
   c) Leads post-événement (webinar, salon...)
   d) Autre (décris)"
```

### Étape 2 : Construire la sequence

Selon les réponses, générer la structure :

**Sequence standard LinkedIn (4 touches) :**

```
JOUR 0 - Message 1 : Icebreaker
- Utiliser le template icebreaker configure
- Objectif : ouvrir la conversation
- Ton : [selon persona.md]

JOUR 3 - Message 2 : Relance douce
- "Salut {prenom}, je me permets de revenir vers toi.
  [Référence au message 1].
  [Question alternative ou reformulee]"
- Objectif : obtenir une réponse
- Si réponse positive -> sortir de la sequence

JOUR 7 - Message 3 : Valeur ajoutee
- "[Partager un contenu, une etude de cas, un insight]
  pertinent pour [secteur/problematique du lead].
  [Question ouverte liee au contenu]"
- Objectif : apporter de la valeur
- Si réponse -> sortir de la sequence

JOUR 14 - Message 4 : Dernier essai
- "Salut {prenom}, je comprends que tu es occupe.
  [Résumé ultra-court de la proposition de valeur].
  Si c'est pas le bon moment, pas de souci.
  [CTA leger : 'dis-moi si ça peut t'interesser un jour']"
- Objectif : dernière tentative avant cloture
```

### Étape 3 : Personnaliser les messages

Pour chaque message de la sequence :

```
"Voici le message [N] de la sequence :

---
[Message généré]
---

Spacing : J+[X] apres le message précédent

Ça te convient ? Tu veux modifier ?
a) C'est bon, passons au suivant
b) Change le ton
c) Change le contenu
d) Change le spacing"
```

### Étape 4 : Valider la sequence complete

```
"Voici ta sequence complete :

SEQUENCE : [Nom de la sequence]
Canal : [LinkedIn / Email / Multicanal]
Cible : [Type de leads]
Durée totale : [X] jours

| # | Jour | Type | Objectif | Longueur |
|---|------|------|----------|----------|
| 1 | J0   | Icebreaker | Ouvrir | ~80 mots |
| 2 | J+3  | Relance | Réponse | ~50 mots |
| 3 | J+7  | Valeur | Engagement | ~70 mots |
| 4 | J+14 | Dernier essai | Cloture | ~40 mots |

LOGIQUE :
- Si réponse positive a n'importe quel message -> sortir de la sequence
- Si réponse négative -> marquer 'Perdu' dans le CRM
- Si pas de réponse apres message 4 -> marquer 'Perdu'

Tu valides cette sequence ?"
```

### Étape 5 : Sauvegarder

Stocker dans `memory/operational/sequences.md` :

```markdown
## [Nom de la sequence]
- Canal : [canal]
- Cible : [cible]
- Nombre de touches : [N]
- Durée : [X] jours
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

### Étape 6 : Proposer la suite

```
"Séquence sauvegardée !

Pour l'utiliser :
- /icebreaker : générer le message 1 pour tes leads
- /followup : lancer les relances selon le calendrier
- /crm : voir quels leads sont dans quelle etape

Tu peux utiliser /followup pour lancer les relances selon le calendrier."
```

## Règles

- TOUJOURS valider chaque message individuellement avec l'utilisateur
- TOUJOURS inclure une logique de sortie (réponse = sortie)
- MAXIMUM 5 touches par sequence (au-dela c'est du spam)
- ESPACEMENT minimum : 3 jours entre chaque message
- CHAQUE message doit apporter de la valeur (pas juste "tu as vu mon message ?")
- VARIER les angles entre les messages (pas la même question 4 fois)
- Le dernier message doit TOUJOURS etre leger et respectueux
