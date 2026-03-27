---
name: icp
description: Definir ou affiner le profil client ideal (ICP) avec des donnees LinkedIn. Genere les mots-cles de recherche et les criteres de scoring.
trigger_keywords:
  - icp
  - client ideal
  - persona
  - cible
  - qui cibler
  - profil ideal
  - target
related_skills:
  - onboarding
  - prospect
  - positioning
  - score
---

# ICP - Profil Client Ideal

Definir ou affiner le profil client ideal avec des donnees concretes.

## Quand activer

- L'utilisateur tape `/icp`
- L'utilisateur veut definir ou affiner sa cible

## Pre-requis

```
1. Lire memory/identity/icp.md -> ICP existant ou [A CONFIGURER]
2. Lire memory/identity/persona.md -> offre de l'utilisateur
3. Lire memory/identity/offer.md -> proposition de valeur
```

## Workflow

### Si ICP deja defini : Mode Affinage

```
"Ton ICP actuel :
- Titres : [titres]
- Secteurs : [secteurs]
- Localisation : [localisation]
- Taille : [taille]

Tu veux :
a) Affiner avec les donnees de prospection (quels leads ont le mieux repondu ?)
b) Ajouter un nouveau segment
c) Modifier les criteres existants
d) Repartir de zero"
```

**Si a)** : Analyser les leads du CRM par statut et score pour identifier les patterns gagnants.

### Si ICP pas defini : Mode Creation

Poser les questions UNE PAR UNE :

```
Question 1 : "Qui est ton client ideal ? Donne-moi le titre de poste.
             Tu peux en donner plusieurs.
             Exemples : CEO, Founder, Directeur Commercial, Coach, Consultant..."
```

```
Question 2 : "Dans quel(s) secteur(s) travaillent tes clients ideaux ?
             - Tech / SaaS
             - Conseil
             - Marketing / Communication
             - Finance / Assurance
             - Immobilier
             - Sante
             - E-commerce
             - Formation / Coaching
             - Industrie
             - RH / Recrutement
             - Autre (preciser)"
```

```
Question 3 : "Ou se trouvent tes clients ideaux ?
             Exemples : France, Belgique, Paris, Europe francophone..."
```

```
Question 4 : "Quelle taille d'entreprise tu cibles ?
             a) Solopreneurs / independants (1-10)
             b) Petites entreprises (11-50)
             c) Moyennes entreprises (51-200)
             d) Grandes entreprises (201+)
             e) Peu importe"
```

```
Question 5 : "Decris ton client ideal en 2-3 phrases.
             Qu'est-ce qui fait que quelqu'un est un BON lead pour toi ?"
```

```
Question 6 : "Y a-t-il des types de personnes a NE PAS contacter ?
             (concurrents, certains secteurs, profils inactifs...)"
```

### Generer les mots-cles de recherche

AUTOMATIQUEMENT generer 8-10 variantes de mots-cles LinkedIn :

```
Basees sur les titres de poste :
- Titre exact en francais
- Titre exact en anglais
- Titre + qualificatif (founder, managing, senior...)
- Titre + secteur
- Titre alternatif/synonyme
- Titre abrege

Exemples pour "CEO" :
1. "CEO"
2. "Chief Executive Officer"
3. "CEO founder"
4. "CEO SaaS"
5. "directeur general"
6. "PDG"
7. "CEO startup"
8. "co-founder CEO"
```

### Valider et sauvegarder

```
"Voici ton ICP :

TITRES CIBLES :
[liste des titres]

SECTEURS :
[liste des secteurs]

LOCALISATION :
[zones geographiques]

TAILLE D'ENTREPRISE :
[tranches]

DESCRIPTION :
[description du client ideal]

EXCLUSIONS :
[criteres d'exclusion]

MOTS-CLES DE RECHERCHE LINKEDIN :
1. [mot-cle 1]
2. [mot-cle 2]
...

Tu valides ?"
```

Ecrire dans `memory/identity/icp.md`.

### Proposer la suite

```
"ICP defini ! Tu peux maintenant :
- /prospect : lancer ta premiere recherche de leads
- /positioning : definir ton positionnement
- /gtm-roadmap : creer ton plan marketing 90 jours"
```

## Regles

- TOUJOURS poser les questions UNE PAR UNE
- TOUJOURS generer les variantes de mots-cles automatiquement
- TOUJOURS inclure des criteres d'exclusion
- Si l'utilisateur n'est pas sur de son ICP, proposer de commencer large et affiner apres une premiere session de prospection
- Mettre a jour icp.md a chaque modification
