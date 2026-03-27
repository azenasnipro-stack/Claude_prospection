---
name: brief
description: Definir le brief creatif de la marque. Couleurs, style graphique, ton visuel, elements recurrents. Sauvegarde dans brand.md pour enrichir les prompts.
trigger_keywords:
  - brief
  - brief creatif
  - identite visuelle
  - charte graphique
  - style visuel
  - couleurs marque
related_skills:
  - visuel
  - visuel-batch
  - gallery
  - meta-creative-test
  - positioning
---

# Brief Creatif - Definition de l'identite visuelle

Definir le brief creatif (couleurs, style, ton, elements visuels) qui sera utilise pour enrichir automatiquement tous les prompts de generation d'images.

## Quand activer

- L'utilisateur tape `/brief`
- L'utilisateur veut definir ou modifier son identite visuelle
- Avant la premiere generation de visuels si `brand.md` est vide

## Pre-requis

```
1. Lire memory/identity/brand.md -> brief actuel (peut etre vide)
2. Lire memory/identity/persona.md -> contexte sur l'utilisateur
3. Lire memory/identity/offer.md -> produit/service (si disponible)
4. Lire memory/identity/icp.md -> public cible (si disponible)
```

## Workflow

### Etape 1 : Etat actuel

Si `brand.md` existe et contient des donnees :
```
"Ton brief creatif actuel :

Marque : [nom]
Couleurs : [couleurs]
Style : [style]
Ton : [ton]
Elements recurrents : [elements]
A eviter : [elements a eviter]

Tu veux le modifier ou repartir de zero ?"
```

Si `brand.md` est vide ou contient `[A CONFIGURER]` :
```
"On va definir ton identite visuelle.
Ca prend 5 minutes et ca ameliore enormement la qualite de tes visuels publicitaires.

C'est parti !"
```

### Etape 2 : Nom et secteur

```
"Question 1/6 : Comment s'appelle ta marque/entreprise ?
Et dans quel secteur tu operes ?

Exemple : 'Kodefast - SaaS pour developpers'
          'Marie Dupont - coaching entrepreneurial'
          'GreenTech Solutions - energie solaire B2B'"
```

### Etape 3 : Couleurs

```
"Question 2/6 : Quelles sont tes couleurs de marque ?

a) J'ai deja des couleurs definies (donne-moi les codes hex ou les noms)
b) Aide-moi a choisir des couleurs

Si b) :
'Quel univers te correspond le mieux ?
1. Confiance & Pro : bleu fonce + blanc + gris
2. Energie & Action : orange + noir + blanc
3. Nature & Bien-etre : vert + beige + blanc
4. Luxe & Premium : noir + or + blanc
5. Tech & Innovation : bleu electrique + violet + blanc
6. Chaleur & Humain : terracotta + creme + brun
7. Autre (decris-moi)'"
```

### Etape 4 : Style graphique

```
"Question 3/6 : Quel style graphique pour tes visuels ?

a) Photorealiste - Photos naturelles, situations reelles
b) Minimaliste - Epure, beaucoup d'espace blanc, elements simples
c) Corporate - Professionnel, structures, graphiques
d) Lifestyle - Ambiance chaleureuse, humain, quotidien
e) Bold/Vibrant - Couleurs vives, contraste fort, dynamique
f) Artistique - Illustrations, textures, style unique
g) Autre (decris-moi)

Tu peux en choisir 1-2 principaux."
```

### Etape 5 : Ton visuel

```
"Question 4/6 : Quel ton pour tes visuels ?

a) Professionnel et serieux
b) Amical et accessible
c) Inspirant et motivant
d) Luxueux et premium
e) Fun et decale
f) Sobre et elegant
g) Energique et dynamique

Choisis celui qui colle le mieux a ta marque."
```

### Etape 6 : Elements recurrents

```
"Question 5/6 : Y a-t-il des elements que tu veux voir revenir dans tes visuels ?

Exemples :
- Type de personnes : 'entrepreneurs 30-45 ans', 'equipes en reunion'
- Lieux : 'bureaux modernes', 'cafes coworking', 'exterieur urbain'
- Objets : 'laptop', 'smartphone', 'cahier'
- Ambiance : 'lumiere naturelle', 'fond epure', 'plan rapproche'

Liste ce qui te semble important (ou tape 'passer')."
```

### Etape 7 : Elements a eviter

```
"Question 6/6 : Y a-t-il des choses a EVITER dans tes visuels ?

Exemples courants :
- Pas de stock photo generique (poignees de main, sourires forces)
- Pas de texte dans l'image (sauf si necessaire)
- Pas de fond blanc pur
- Pas de personnes trop jeunes/trop agees
- Pas de couleurs fluo

Liste ce que tu veux eviter (ou tape 'passer')."
```

### Etape 8 : Resume et validation

```
"=== TON BRIEF CREATIF ===

Marque : [nom]
Secteur : [secteur]

COULEURS :
- Principale : [couleur 1]
- Secondaire : [couleur 2]
- Accent : [couleur 3]

STYLE : [style choisi]
TON : [ton choisi]

ELEMENTS RECURRENTS :
- [element 1]
- [element 2]
- [element 3]

A EVITER :
- [element 1]
- [element 2]

---

Ce brief sera utilise automatiquement pour enrichir
TOUS les prompts de generation de visuels (/visuel, /visuel-batch).

Ca te convient ? (oui / modifier une section)"
```

### Etape 9 : Sauvegarde

Si valide :

```
Sauvegarder dans memory/identity/brand.md :

# Brief Creatif - [Marque]

## Identite
- **Marque** : [nom]
- **Secteur** : [secteur]

## Couleurs
- **Principale** : [couleur 1]
- **Secondaire** : [couleur 2]
- **Accent** : [couleur 3]

## Style graphique
[style choisi + description]

## Ton visuel
[ton choisi + description]

## Elements recurrents
- [element 1]
- [element 2]
- [element 3]

## A eviter
- [element 1]
- [element 2]

## Enrichissement prompt automatique
Style : "[style] photography/illustration"
Ton : "[ton] aesthetic"
Couleurs : "featuring [couleurs] color palette"
Qualite : "professional commercial quality, suitable for social media advertising"
Negative : "[elements a eviter]"

---
Derniere MAJ : [date]
```

```
"Brief creatif sauvegarde !

A partir de maintenant, tous tes visuels generes avec /visuel ou /visuel-batch
seront automatiquement enrichis avec cette identite visuelle.

Prochaines etapes :
- /visuel : generer ton premier visuel avec ce brief
- /visuel-batch : generer des variations pour une campagne
- /ad-copy : ecrire les textes publicitaires assortis
- /meta-campaign : lancer une campagne Meta Ads"
```

## Regles

- TOUJOURS sauvegarder dans memory/identity/brand.md
- NE PAS ecraser brand.md si il contient deja des donnees -> demander si on modifie ou remplace
- TOUJOURS inclure la section "Enrichissement prompt automatique" pour que /visuel et /visuel-batch puissent l'utiliser directement
- TOUJOURS poser les 6 questions dans l'ordre (mais permettre de "passer" les optionnelles)
- TOUJOURS montrer le resume complet avant de sauvegarder
- Si l'utilisateur a deja un ICP defini, adapter les suggestions de style et ton au public cible
- Si l'utilisateur a deja une offre definie, adapter les elements recurrents au produit/service
