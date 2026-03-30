---
description: A/B test de créatives Meta Ads. Générer visuels, deployer les variantes, mesurer les performances, identifier le gagnant.
---
# Meta Creative Test - A/B Test de Creatives

Tester systematiquement différentes créatives pour trouver les gagnantes.

## Quand activer

- L'utilisateur tape `/meta-creative-test`
- L'utilisateur veut tester différentes publicites Meta

## Prérequis

```
1. Vérifier Meta Ads connecté
   Si erreur -> "Meta Ads n'est pas connecté. Lance /meta-ads-setup d'abord."

2. Au moins 1 campagne active
3. Lire memory/identity/brand.md -> identité visuelle
4. Lire memory/identity/offer.md -> proposition de valeur
```

## Workflow

### Étape 1 : Stratégie de test

```
"On va tester des créatives pour trouver ce qui fonctionne le mieux.

Qu'est-ce que tu veux tester ?
a) VISUELS : même texte, différentes images
b) TEXTES : même image, différents textes
c) FORMATS : image vs carousel vs video
d) ANGLES : différents messages (bénéfice vs problème vs social proof)
e) TOUT : test complet (je généré les variantes)"
```

### Étape 2 : Définir les variantes

**TEST VISUELS :**
```
"Je vais générer 3-5 variantes visuelles. Même texte, images différentes.

VARIANTE A : [Style photorealiste - situation professionnelle]
VARIANTE B : [Style graphique - couleurs vives + texte overlay]
VARIANTE C : [Style minimaliste - fond uni + element central]
VARIANTE D : [Style lifestyle - utilisation du produit/service]
VARIANTE E : [Style social proof - avec témoignage/chiffre]

Modèle recommandé : Gemini Flash (gratuit via OpenRouter)

On généré ?"
```

**TEST TEXTES :**
```
"3-5 variantes de texte. Même visuel, messages différents.

VARIANTE A (Bénéfice direct) :
Primary: "[Bénéfice principal en 1 phrase]"
Headline: "[Résultat concret]"

VARIANTE B (Problème-solution) :
Primary: "[Question sur la douleur + solution]"
Headline: "[Comment resoudre]"

VARIANTE C (Social proof) :
Primary: "[Chiffre ou témoignage + résultat]"
Headline: "[Credibilite]"

VARIANTE D (Urgence/FOMO) :
Primary: "[Offre limitée ou rarete]"
Headline: "[CTA avec deadline]"

VARIANTE E (Story) :
Primary: "[Mini histoire : avant/apres]"
Headline: "[Transformation]"
"
```

**TEST FORMATS :**
```
"Tester le même message dans différents formats :

VARIANTE A : Image statique (1080x1080)
VARIANTE B : Carousel (3-5 slides)
VARIANTE C : Video courte (si disponible)

Chaque format avec le même texte publicitaire."
```

### Étape 3 : Générer les créatives

Pour les visuels, utiliser `/visuel-batch` :

```
Pour chaque variante visuelle :
1. Générer le prompt enrichi (basée sur brand.md + brief)
2. Appeler OpenRouter via curl (Gemini Flash gratuit)
3. Sauvegarder dans generated/[campagne]/
4. Logger dans Airtable table Visuels

"Visuels générés :
- Variante A : [apercu] -> generated/[campagne]/test-A.png
- Variante B : [apercu] -> generated/[campagne]/test-B.png
- Variante C : [apercu] -> generated/[campagne]/test-C.png

Coût : Gratuit (Gemini Flash)

Tu valides ces visuels pour le test ?"
```

### Étape 4 : Deployer le test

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
- Même audience pour toutes les variantes (sinon le test est biaise)
- Budget egal pour chaque variante
- Minimum 3-5 jours de test
- Minimum 1000 impressions par variante pour des résultats significatifs

Deploiement :
1. Créer les ad créatives via mcp__meta-ads__create_ad_creative()
2. Créer les ads via mcp__meta-ads__create_ad()
3. Toutes dans le même ad set

"Test deploye ! Ne touche a rien pendant 5 jours minimum."
```

### Étape 5 : Analyser les résultats (apres 5+ jours)

```
mcp__meta-ads__get_ad_insights() pour chaque variante

"=== RESULTATS DU TEST CREATIVE ===

Période : [dates] | Durée : [X] jours

| Variante | Impressions | CTR | CPC | Conv. | Coût/Conv. | ROAS |
|----------|------------|-----|-----|-------|------------|------|
| A [desc] | [X] | [X]% | [X] EUR | [X] | [X] EUR | [X]x |
| B [desc] | [X] | [X]% | [X] EUR | [X] | [X] EUR | [X]x |
| C [desc] | [X] | [X]% | [X] EUR | [X] | [X] EUR | [X]x |

GAGNANT : Variante [X]
- Meilleur CTR : +[X]% vs moyenne
- Meilleur coût/conversion : [X] EUR
- Confiance : [Haute / Moyenne / A confirmer]

PERDANT : Variante [X]
- CTR le plus bas : [X]%
- Action : PAUSER

APPRENTISSAGE :
- [Ce qu'on a appris - ex: 'Les visuels minimalistes performent mieux']
- [Sauvegarder dans memory/knowledge/lessons.md]"
```

### Étape 6 : Actions post-test

```
"Recommandations :

1. GARDER : Variante [X] (gagnante) -> augmenter le budget
2. PAUSER : Variante [X] (perdante) -> arreter
3. ITÉRER : Créer 2-3 nouvelles variantes inspirées du gagnant

Nouveau test possible :
- Garder le visuel gagnant, tester de nouveaux textes
- Garder le texte gagnant, tester de nouveaux visuels
- Tester le gagnant sur une nouvelle audience

Tu veux lancer un nouveau cycle de test ?"
```

### Étape 7 : Logger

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

### Étape 8 : Suite

```
"Test terminé !

Prochaines étapes :
- /visuel : générer de nouvelles variantes basées sur le gagnant
- /meta-perf : analyser l'impact sur les performances globales
- /report : rapport complet
- /meta-creative-test : lancer un nouveau cycle de test"
```

## Règles

- TOUJOURS tester UNE variable a la fois (visuels OU textes OU formats)
- TOUJOURS utiliser la MEME audience pour toutes les variantes
- TOUJOURS attendre minimum 5 jours et 1000 impressions/variante
- TOUJOURS sauvegarder les apprentissages dans lessons.md
- TOUJOURS mettre a jour le statut des visuels dans Airtable
- NE PAS modifier un test en cours
- NE PAS tirer de conclusions avec moins de 500 impressions/variante
- TOUJOURS confirmer la génération des visuels avant de générer
- TOUJOURS demander validation des visuels avant déploiement
- Maximum 5 variantes par test (au-dela, le budget est trop dilue)
