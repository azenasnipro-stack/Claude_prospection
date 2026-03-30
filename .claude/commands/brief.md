---
description: Définir le brief créatif de la marque. Couleurs, style graphique, ton visuel, éléments récurrents. Sauvegardé dans brand.md pour enrichir les prompts.
---
# Brief Créatif - Définition de l'identité visuelle

Définir le brief créatif (couleurs, style, ton, éléments visuels) qui sera utilisé pour enrichir automatiquement tous les prompts de génération d'images.

## Quand activer

- L'utilisateur tape `/brief`
- L'utilisateur veut définir ou modifier son identité visuelle
- Avant la première génération de visuels si `brand.md` est vide

## Prérequis

```
1. Lire memory/identity/brand.md -> brief actuel (peut être vide)
2. Lire memory/identity/persona.md -> contexte sur l'utilisateur
3. Lire memory/identity/offer.md -> produit/service (si disponible)
4. Lire memory/identity/persona.md (section Client Idéal) -> public cible (si disponible)
```

## Workflow

### Étape 1 : État actuel

Si `brand.md` existe et contient des données :
```
"Ton brief créatif actuel :

Marque : [nom]
Couleurs : [couleurs]
Style : [style]
Ton : [ton]
Éléments récurrents : [éléments]
À éviter : [éléments à éviter]

Tu veux le modifier ou repartir de zéro ?"
```

Si `brand.md` est vide ou contient `[À CONFIGURER]` :
```
"On va définir ton identité visuelle.
Ça prend 5 minutes et ça améliore énormément la qualité de tes visuels publicitaires.

C'est parti !"
```

### Étape 2 : Nom et secteur

```
"Question 1/6 : Comment s'appelle ta marque/entreprise ?
Et dans quel secteur tu opères ?

Exemple : 'Kodefast - SaaS pour développeurs'
          'Marie Dupont - coaching entrepreneurial'
          'GreenTech Solutions - énergie solaire B2B'"
```

### Étape 3 : Couleurs

```
"Question 2/6 : Quelles sont tes couleurs de marque ?

a) J'ai déjà des couleurs définies (donne-moi les codes hex ou les noms)
b) Aide-moi à choisir des couleurs

Si b) :
'Quel univers te correspond le mieux ?
1. Confiance & Pro : bleu foncé + blanc + gris
2. Énergie & Action : orange + noir + blanc
3. Nature & Bien-être : vert + beige + blanc
4. Luxe & Premium : noir + or + blanc
5. Tech & Innovation : bleu électrique + violet + blanc
6. Chaleur & Humain : terracotta + crème + brun
7. Autre (décris-moi)'"
```

### Étape 4 : Style graphique

```
"Question 3/6 : Quel style graphique pour tes visuels ?

a) Photoréaliste - Photos naturelles, situations réelles
b) Minimaliste - Épuré, beaucoup d'espace blanc, éléments simples
c) Corporate - Professionnel, structuré, graphiques
d) Lifestyle - Ambiance chaleureuse, humain, quotidien
e) Bold/Vibrant - Couleurs vives, contraste fort, dynamique
f) Artistique - Illustrations, textures, style unique
g) Autre (décris-moi)

Tu peux en choisir 1-2 principaux."
```

### Étape 5 : Ton visuel

```
"Question 4/6 : Quel ton pour tes visuels ?

a) Professionnel et sérieux
b) Amical et accessible
c) Inspirant et motivant
d) Luxueux et premium
e) Fun et décalé
f) Sobre et élégant
g) Énergique et dynamique

Choisis celui qui colle le mieux à ta marque."
```

### Étape 6 : Éléments récurrents

```
"Question 5/6 : Y a-t-il des éléments que tu veux voir revenir dans tes visuels ?

Exemples :
- Type de personnes : 'entrepreneurs 30-45 ans', 'équipes en réunion'
- Lieux : 'bureaux modernes', 'cafés coworking', 'extérieur urbain'
- Objets : 'laptop', 'smartphone', 'cahier'
- Ambiance : 'lumière naturelle', 'fond épuré', 'plan rapproché'

Liste ce qui te semble important (ou tape 'passer')."
```

### Étape 7 : Éléments à éviter

```
"Question 6/6 : Y a-t-il des choses à ÉVITER dans tes visuels ?

Exemples courants :
- Pas de stock photo générique (poignées de main, sourires forcés)
- Pas de texte dans l'image (sauf si nécessaire)
- Pas de fond blanc pur
- Pas de personnes trop jeunes/trop âgées
- Pas de couleurs fluo

Liste ce que tu veux éviter (ou tape 'passer')."
```

### Étape 8 : Résumé et validation

```
"=== TON BRIEF CRÉATIF ===

Marque : [nom]
Secteur : [secteur]

COULEURS :
- Principale : [couleur 1]
- Secondaire : [couleur 2]
- Accent : [couleur 3]

STYLE : [style choisi]
TON : [ton choisi]

ÉLÉMENTS RÉCURRENTS :
- [élément 1]
- [élément 2]
- [élément 3]

À ÉVITER :
- [élément 1]
- [élément 2]

---

Ce brief sera utilisé automatiquement pour enrichir
TOUS les prompts de génération de visuels (/visuel, /visuel-batch).

Ça te convient ? (oui / modifier une section)"
```

### Étape 9 : Sauvegarder

Si validé :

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

## Éléments récurrents
- [élément 1]
- [élément 2]
- [élément 3]

## À éviter
- [élément 1]
- [élément 2]

## Enrichissement prompt automatique
Style : "[style] photography/illustration"
Ton : "[ton] aesthetic"
Couleurs : "featuring [couleurs] color palette"
Qualité : "professional commercial quality, suitable for social media advertising"
Negative : "[éléments à éviter]"

---
Dernière MAJ : [date]
```

```
"Brief créatif sauvegardé !

À partir de maintenant, tous tes visuels générés avec /visuel ou /visuel-batch
seront automatiquement enrichis avec cette identité visuelle.

Prochaines étapes :
- /visuel : générer ton premier visuel avec ce brief
- /visuel-batch : générer des variations pour une campagne
- /ad-copy : écrire les textes publicitaires assortis
- /meta-campaign : lancer une campagne Meta Ads"
```

## Règles

- TOUJOURS sauvegarder dans memory/identity/brand.md
- NE PAS écraser brand.md s'il contient déjà des données -> demander si on modifie ou remplace
- TOUJOURS inclure la section "Enrichissement prompt automatique" pour que /visuel et /visuel-batch puissent l'utiliser directement
- TOUJOURS poser les 6 questions dans l'ordre (mais permettre de "passer" les optionnelles)
- TOUJOURS montrer le résumé complet avant de sauvegarder
- Si l'utilisateur a déjà un ICP défini, adapter les suggestions de style et ton au public cible
- Si l'utilisateur a déjà une offre définie, adapter les éléments récurrents au produit/service
