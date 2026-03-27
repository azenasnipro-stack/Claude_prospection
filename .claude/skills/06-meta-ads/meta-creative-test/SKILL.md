---
name: meta-creative-test
description: A/B test de creatives Meta Ads. Generer visuels, deployer les variantes, mesurer les performances, identifier le gagnant.
trigger_keywords:
  - meta creative test
  - test creative
  - a/b test meta
  - tester visuels
  - creative testing
  - test annonce facebook
related_skills:
  - meta-campaign
  - meta-perf
  - visuel
  - visuel-batch
  - ad-copy
  - brief
---

# Meta Creative Test - A/B Test de Creatives

Tester systematiquement differentes creatives pour trouver les gagnantes.

## Quand activer

- L'utilisateur tape `/meta-creative-test`
- L'utilisateur veut tester differentes publicites Meta

## Pre-requis

```
1. Verifier Meta Ads connecte
   Si erreur -> "Meta Ads n'est pas connecte. Lance /meta-ads-setup d'abord."

2. Au moins 1 campagne active
3. Lire memory/identity/brand.md -> identite visuelle
4. Lire memory/identity/offer.md -> proposition de valeur
```

## Workflow

### Etape 1 : Strategie de test

```
"On va tester des creatives pour trouver ce qui fonctionne le mieux.

Qu'est-ce que tu veux tester ?
a) VISUELS : meme texte, differentes images
b) TEXTES : meme image, differents textes
c) FORMATS : image vs carousel vs video
d) ANGLES : differents messages (benefice vs probleme vs social proof)
e) TOUT : test complet (je genere les variantes)"
```

### Etape 2 : Definir les variantes

**TEST VISUELS :**
```
"Je vais generer 3-5 variantes visuelles. Meme texte, images differentes.

VARIANTE A : [Style photorealiste - situation professionnelle]
VARIANTE B : [Style graphique - couleurs vives + texte overlay]
VARIANTE C : [Style minimaliste - fond uni + element central]
VARIANTE D : [Style lifestyle - utilisation du produit/service]
VARIANTE E : [Style social proof - avec temoignage/chiffre]

Modele fal.ai recommande : flux-2-pro ($0.055/image)
Cout total : ~$0.28 (5 images)

On genere ?"
```

**TEST TEXTES :**
```
"3-5 variantes de texte. Meme visuel, messages differents.

VARIANTE A (Benefice direct) :
Primary: "[Benefice principal en 1 phrase]"
Headline: "[Resultat concret]"

VARIANTE B (Probleme-solution) :
Primary: "[Question sur la douleur + solution]"
Headline: "[Comment resoudre]"

VARIANTE C (Social proof) :
Primary: "[Chiffre ou temoignage + resultat]"
Headline: "[Credibilite]"

VARIANTE D (Urgence/FOMO) :
Primary: "[Offre limitee ou rarete]"
Headline: "[CTA avec deadline]"

VARIANTE E (Story) :
Primary: "[Mini histoire : avant/apres]"
Headline: "[Transformation]"
"
```

**TEST FORMATS :**
```
"Tester le meme message dans differents formats :

VARIANTE A : Image statique (1080x1080)
VARIANTE B : Carousel (3-5 slides)
VARIANTE C : Video courte (si disponible)

Chaque format avec le meme texte publicitaire."
```

### Etape 3 : Generer les creatives

Pour les visuels, utiliser `/visuel-batch` :

```
Pour chaque variante visuelle :
1. Generer le prompt enrichi (basee sur brand.md + brief)
2. Appeler fal.ai via curl
3. Sauvegarder dans generated/[campagne]/
4. Logger dans Airtable table Visuels

"Visuels generes :
- Variante A : [apercu] -> generated/[campagne]/test-A.png
- Variante B : [apercu] -> generated/[campagne]/test-B.png
- Variante C : [apercu] -> generated/[campagne]/test-C.png

Cout total : $[X]

Tu valides ces visuels pour le test ?"
```

### Etape 4 : Deployer le test

```
Structure du test :

CAMPAGNE : [Campagne existante ou nouvelle]
AD SET : [Audience identique pour toutes les variantes]
Budget : [X] EUR/jour par variante

ANNONCES :
- Creative Test A : [description] -> ACTIVE
- Creative Test B : [description] -> ACTIVE
- Creative Test C : [description] -> ACTIVE

IMPORTANT :
- Meme audience pour toutes les variantes (sinon le test est biaise)
- Budget egal pour chaque variante
- Minimum 3-5 jours de test
- Minimum 1000 impressions par variante pour des resultats significatifs

Deploiement :
1. Creer les ad creatives via mcp__meta-ads__create_ad_creative()
2. Creer les ads via mcp__meta-ads__create_ad()
3. Toutes dans le meme ad set

"Test deploye ! Ne touche a rien pendant 5 jours minimum."
```

### Etape 5 : Analyser les resultats (apres 5+ jours)

```
mcp__meta-ads__get_ad_insights() pour chaque variante

"=== RESULTATS DU TEST CREATIVE ===

Periode : [dates] | Duree : [X] jours

| Variante | Impressions | CTR | CPC | Conv. | Cout/Conv. | ROAS |
|----------|------------|-----|-----|-------|------------|------|
| A [desc] | [X] | [X]% | [X] EUR | [X] | [X] EUR | [X]x |
| B [desc] | [X] | [X]% | [X] EUR | [X] | [X] EUR | [X]x |
| C [desc] | [X] | [X]% | [X] EUR | [X] | [X] EUR | [X]x |

GAGNANT : Variante [X]
- Meilleur CTR : +[X]% vs moyenne
- Meilleur cout/conversion : [X] EUR
- Confiance : [Haute / Moyenne / A confirmer]

PERDANT : Variante [X]
- CTR le plus bas : [X]%
- Action : PAUSER

APPRENTISSAGE :
- [Ce qu'on a appris - ex: 'Les visuels minimalistes performent mieux']
- [Sauvegarder dans memory/knowledge/lessons.md]"
```

### Etape 6 : Actions post-test

```
"Recommandations :

1. GARDER : Variante [X] (gagnante) -> augmenter le budget
2. PAUSER : Variante [X] (perdante) -> arreter
3. ITERER : Creer 2-3 nouvelles variantes inspirees du gagnant

Nouveau test possible :
- Garder le visuel gagnant, tester de nouveaux textes
- Garder le texte gagnant, tester de nouveaux visuels
- Tester le gagnant sur une nouvelle audience

Tu veux lancer un nouveau cycle de test ?"
```

### Etape 7 : Logger

```
1. Mettre a jour Airtable (table Visuels) :
   - Variante gagnante : Statut = "Valide"
   - Variantes perdantes : Statut = "Rejete"

2. Sauvegarder l'apprentissage dans memory/knowledge/lessons.md :
   "## Test Creative [date]
   - Campagne : [nom]
   - Gagnant : [description]
   - Apprentissage : [insight]"
```

### Etape 8 : Suite

```
"Test termine !

Prochaines etapes :
- /visuel : generer de nouvelles variantes basees sur le gagnant
- /meta-perf : analyser l'impact sur les performances globales
- /report : rapport complet
- /meta-creative-test : lancer un nouveau cycle de test"
```

## Regles

- TOUJOURS tester UNE variable a la fois (visuels OU textes OU formats)
- TOUJOURS utiliser la MEME audience pour toutes les variantes
- TOUJOURS attendre minimum 5 jours et 1000 impressions/variante
- TOUJOURS sauvegarder les apprentissages dans lessons.md
- TOUJOURS mettre a jour le statut des visuels dans Airtable
- NE PAS modifier un test en cours
- NE PAS tirer de conclusions avec moins de 500 impressions/variante
- TOUJOURS afficher le cout de generation fal.ai avant de generer
- TOUJOURS demander validation des visuels avant deploiement
- Maximum 5 variantes par test (au-dela, le budget est trop dilue)
