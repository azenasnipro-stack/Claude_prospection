---
description: Définir ou affiner le profil client ideal (ICP) avec des donnees LinkedIn. Généré les mots-clés de recherche et les critères de scoring.
---
# ICP - Profil Client Ideal

Définir ou affiner le profil client ideal avec des donnees concretes.

## Quand activer

- L'utilisateur tape `/icp`
- L'utilisateur veut définir ou affiner sa cible

## Prérequis

```
1. Lire memory/identity/persona.md (section Client Ideal) -> ICP existant ou [A CONFIGURER]
2. Lire memory/identity/persona.md -> offre de l'utilisateur
3. Lire memory/identity/offer.md -> proposition de valeur
```

## Workflow

### Si ICP déjà défini : Mode Affinage

```
"Ton ICP actuel :
- Titres : [titres]
- Secteurs : [secteurs]
- Localisation : [localisation]
- Taille : [taille]

Tu veux :
a) Affiner avec les donnees de prospection (quels leads ont le mieux repondu ?)
b) Ajouter un nouveau segment
c) Modifier les critères existants
d) Repartir de zero"
```

**Si a)** : Analyser les leads du CRM par statut et score pour identifier les patterns gagnants.

### Si ICP pas défini : Mode Création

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
Question 5 : "Décris ton client ideal en 2-3 phrases.
             Qu'est-ce qui fait que quelqu'un est un BON lead pour toi ?"
```

```
Question 6 : "Y a-t-il des types de personnes a NE PAS contacter ?
             (concurrents, certains secteurs, profils inactifs...)"
```

### Générer les mots-clés de recherche

AUTOMATIQUEMENT générer 8-10 variantes de mots-clés LinkedIn :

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
5. "directeur général"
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
[critères d'exclusion]

MOTS-CLES DE RECHERCHE LINKEDIN :
1. [mot-clé 1]
2. [mot-clé 2]
...

Tu valides ?"
```

Écrire dans `memory/identity/persona.md (section Client Ideal)`.

### Proposer la suite

```
"ICP défini ! Tu peux maintenant :
- /prospect : lancer ta première recherche de leads
- /positioning : définir ton positionnement
- /roadmap : créer ton plan marketing 90 jours"
```

## Règles

- TOUJOURS poser les questions UNE PAR UNE
- TOUJOURS générer les variantes de mots-clés automatiquement
- TOUJOURS inclure des critères d'exclusion
- Si l'utilisateur n'est pas sur de son ICP, proposer de commencer large et affiner apres une première session de prospection
- Mettre a jour persona.md (section Client Ideal) a chaque modification
