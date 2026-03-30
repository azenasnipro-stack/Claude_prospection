---
description: Écrire des textes publicitaires optimisés pour Google Ads et Meta Ads. Respecte les limites de caractères, teste les variantes, intégré le positionnement.
---
# Ad Copy - Textes Publicitaires

Écrire des textes optimisés pour Google Ads et Meta Ads.

## Quand activer

- L'utilisateur tape `/ad-copy`
- L'utilisateur demande d'écrire des textes publicitaires

## Prérequis

```
1. Lire memory/identity/persona.md -> nom, entreprise
2. Lire memory/identity/offer.md -> positionnement, proposition de valeur
3. Lire memory/identity/persona.md (section Client Ideal) -> audience cible, douleurs
4. Lire memory/identity/brand.md -> ton de la marque
```

## Workflow

### Étape 1 : Briefing

```
"Pour quel canal tu veux des textes pub ?

a) Google Ads (Search)
b) Meta Ads (Facebook / Instagram)
c) Les deux
d) LinkedIn Ads

Quel est l'objectif de la campagne ?
a) Générer des leads (formulaire, démo, call)
b) Vendre un produit/service
c) Gagner en visibilité (trafic)
d) Promouvoir un contenu (webinar, article, ebook)"
```

### Étape 2 : Générer les textes

**GOOGLE ADS (Search) :**

Limites strictes :
- Headline 1 : 30 caractères max
- Headline 2 : 30 caractères max
- Headline 3 : 30 caractères max
- Description 1 : 90 caractères max
- Description 2 : 90 caractères max
- Display URL path : 15 car. x 2

```
Générer 3-5 variantes :

VARIANTE A (Bénéfice direct) :
H1: [Bénéfice principal] (XX car.)
H2: [Pour qui] (XX car.)
H3: [Preuve sociale] (XX car.)
D1: [Développement bénéfice + CTA] (XX car.)
D2: [Differenciation + urgence] (XX car.)
Path: /[mot-clé]/[action]

VARIANTE B (Problème-solution) :
H1: [Problème du client] (XX car.)
H2: [Solution] (XX car.)
H3: [CTA] (XX car.)
D1: [Comment ça marche + résultat] (XX car.)
D2: [Garantie ou offre] (XX car.)
```

**META ADS (Facebook/Instagram) :**

Limites recommandées :
- Primary text : 125 caractères (visible avant "voir plus")
- Headline : 40 caractères
- Description : 30 caractères
- CTA button : choix parmi les options Meta

```
Générer 3-5 variantes :

VARIANTE A (Story) :
Primary: "[Accroche personnelle + problème + solution]" (XX car.)
Headline: "[Bénéfice clé]" (XX car.)
Description: "[Urgence/offre]" (XX car.)
CTA: [Learn More / Sign Up / Get Offer / Book Now]

VARIANTE B (Social proof) :
Primary: "[Chiffre/témoignage + résultat]" (XX car.)
Headline: "[Proposition de valeur]" (XX car.)
Description: "[Action]" (XX car.)
CTA: [...]
```

### Étape 3 : Afficher et valider

```
"Voici tes textes pub :

=== GOOGLE ADS ===
[Tableau des variantes avec compteur de caractères]

=== META ADS ===
[Tableau des variantes avec compteur de caractères]

Chaque variante respecte les limites de caractères.

Tu veux :
a) Valider et utiliser pour une campagne
b) Modifier une variante
c) Générer plus de variantes
d) Adapter pour un autre canal"
```

### Étape 4 : Sauvegarder

Stocker dans la table Contenu :
```
mcp__airtable__create_record(
  fields: {
    "Titre": "Ad Copy - [campagne]",
    "Type": "Ad Copy",
    "Statut": "Brouillon",
    "Contenu": toutes_les_variantes,
    "Plateforme": canal
  }
)
```

### Étape 5 : Suite

```
"Textes prêts ! Pour les utiliser :

- /google-campaign : créer la campagne Google Ads avec ces textes
- /meta-campaign : créer la campagne Meta avec ces textes
- /visuel : générer les visuels qui accompagnent ces textes
- /brief : définir le brief créatif visuel"
```

## Formules d'ad copy efficaces

### AIDA (Attention, Intérêt, Désir, Action)
- Attention : hook choc ou question
- Intérêt : développement du problème
- Désir : solution + preuve
- Action : CTA clair

### PAS (Problem, Agitate, Solution)
- Problem : identifier la douleur
- Agitate : amplifier les conséquences
- Solution : présenter l'offre

### BAB (Before, After, Bridge)
- Before : situation actuelle (douleur)
- After : situation désirée (résultat)
- Bridge : comment y arriver (ton offre)

## Règles

- TOUJOURS respecter les limites de caractères (afficher le compteur)
- TOUJOURS générer au moins 3 variantes pour A/B test
- TOUJOURS inclure un CTA clair dans chaque variante
- NE PAS utiliser de spam words (gratuit, urgent, incroyable, sans effort)
- NE PAS faire de fausses promesses ou de claims non vérifiables
- TOUJOURS adapter le ton au canal (Google = direct, Meta = storytelling)
- TOUJOURS baser les textes sur le positionnement de offer.md
