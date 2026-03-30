---
description: Définir le brief créatif de la marque. Couleurs, style graphique, ton visuel, elements récurrents. Sauvegardé dans brand.md pour enrichir les prompts.
---
# Brief Créatif - Définition de l'identité visuelle

Définir le brief créatif (couleurs, style, ton, elements visuels) qui sera utilise pour enrichir automatiquement tous les prompts de génération d'images.

## Quand activer

- L'utilisateur tape `/brief`
- L'utilisateur veut définir ou modifier son identité visuelle
- Avant la première génération de visuels si `brand.md` est vide

## Prérequis

```
1. Lire memory/identity/brand.md -> brief actuel (peut etre vide)
2. Lire memory/identity/persona.md -> contexte sur l'utilisateur
3. Lire memory/identity/offer.md -> produit/service (si disponible)
4. Lire memory/identity/persona.md (section Client Ideal) -> public cible (si disponible)
```

## Workflow

### Étape 1 : État actuel

Si `brand.md` existe et contient des donnees :
```
"Ton brief créatif actuel :

Marque : [nom]
Couleurs : [couleurs]
Style : [style]
Ton : [ton]
Elements récurrents : [elements]
À éviter : [elements à éviter]

Tu veux le modifier ou repartir de zero ?"
```

Si `brand.md` est vide ou contient `[A CONFIGURER]` :
```
"On va définir ton identité visuelle.
Ça prend 5 minutes et ça améliore énormément la qualite de tes visuels publicitaires.

C'est parti !"
```

### Étape 2 : Nom et secteur

```
"Question 1/6 : Comment s'appelle ta marque/entreprise ?
Et dans quel secteur tu operes ?

Exemple : 'Kodefast - SaaS pour developpers'
          'Marie Dupont - coaching entrepreneurial'
          'GreenTech Solutions - energie solaire B2B'"
```

### Étape 3 : Couleurs

```
"Question 2/6 : Quelles sont tes couleurs de marque ?

a) J'ai déjà des couleurs définies (donne-moi les codes hex ou les noms)
b) Aide-moi a choisir des couleurs

Si b) :
'Quel univers te correspond le mieux ?
1. Confiance & Pro : bleu fonce + blanc + gris
2. Energie & Action : orange + noir + blanc
3. Nature & Bien-etre : vert + beige + blanc
4. Luxe & Premium : noir + or + blanc
5. Tech & Innovation : bleu electrique + violet + blanc
6. Chaleur & Humain : terracotta + creme + brun
7. Autre (décris-moi)'"
```

### Étape 4 : Style graphique

```
"Question 3/6 : Quel style graphique pour tes visuels ?

a) Photorealiste - Photos naturelles, situations reelles
b) Minimaliste - Epure, beaucoup d'espace blanc, elements simples
c) Corporate - Professionnel, structures, graphiques
d) Lifestyle - Ambiance chaleureuse, humain, quotidien
e) Bold/Vibrant - Couleurs vives, contraste fort, dynamique
f) Artistique - Illustrations, textures, style unique
g) Autre (décris-moi)

Tu peux en choisir 1-2 principaux."
```

### Étape 5 : Ton visuel

```
"Question 4/6 : Quel ton pour tes visuels ?

a) Professionnel et serieux
b) Amical et accessible
c) Inspirant et motivant
d) Luxueux et premium
e) Fun et décalé
f) Sobre et elegant
g) Energique et dynamique

Choisis celui qui colle le mieux a ta marque."
```

### Étape 6 : Éléments récurrents

```
"Question 5/6 : Y a-t-il des elements que tu veux voir revenir dans tes visuels ?

Exemples :
- Type de personnes : 'entrepreneurs 30-45 ans', 'equipes en réunion'
- Lieux : 'bureaux modernes', 'cafes coworking', 'exterieur urbain'
- Objets : 'laptop', 'smartphone', 'cahier'
- Ambiance : 'lumiere naturelle', 'fond epure', 'plan rapproche'

Liste ce qui te semble important (ou tape 'passer')."
```

### Étape 7 : Éléments à éviter

```
"Question 6/6 : Y a-t-il des choses a EVITER dans tes visuels ?

Exemples courants :
- Pas de stock photo générique (poignees de main, sourires forces)
- Pas de texte dans l'image (sauf si nécessaire)
- Pas de fond blanc pur
- Pas de personnes trop jeunes/trop agees
- Pas de couleurs fluo

Liste ce que tu veux eviter (ou tape 'passer')."
```

### Étape 8 : Résumé et validation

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

À ÉVITER :
- [element 1]
- [element 2]

---

Ce brief sera utilise automatiquement pour enrichir
TOUS les prompts de génération de visuels (/visuel, /visuel-batch).

Ça te convient ? (oui / modifier une section)"
```

### Étape 9 : Sauvegardé

Si valide :

```
Sauvegarder dans memory/identity/brand.md :

# Brief Créatif - [Marque]

## Identité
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

## Elements récurrents
- [element 1]
- [element 2]
- [element 3]

## À éviter
- [element 1]
- [element 2]

## Enrichissement prompt automatique
Style : "[style] photography/illustration"
Ton : "[ton] aesthetic"
Couleurs : "featuring [couleurs] color palette"
Qualite : "professional commercial quality, suitable for social media advertising"
Negative : "[elements à éviter]"

---
Dernière MAJ : [date]
```

```
"Brief créatif sauvegardé !

A partir de maintenant, tous tes visuels générés avec /visuel ou /visuel-batch
seront automatiquement enrichis avec cette identité visuelle.

Prochaines étapes :
- /visuel : générer ton premier visuel avec ce brief
- /visuel-batch : générer des variations pour une campagne
- /ad-copy : écrire les textes publicitaires assortis
- /meta-campaign : lancer une campagne Meta Ads"
```

## Règles

- TOUJOURS sauvegarder dans memory/identity/brand.md
- NE PAS ecraser brand.md si il contient déjà des donnees -> demander si on modifie ou remplace
- TOUJOURS inclure la section "Enrichissement prompt automatique" pour que /visuel et /visuel-batch puissent l'utiliser directement
- TOUJOURS poser les 6 questions dans l'ordre (mais permettre de "passer" les optionnelles)
- TOUJOURS montrer le résumé complet avant de sauvegarder
- Si l'utilisateur a déjà un ICP défini, adapter les suggestions de style et ton au public cible
- Si l'utilisateur a déjà une offre définie, adapter les elements récurrents au produit/service
