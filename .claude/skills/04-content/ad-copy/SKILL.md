---
name: ad-copy
description: Ecrire des textes publicitaires optimises pour Google Ads et Meta Ads. Respecte les limites de caracteres, teste les variantes, integre le positionnement.
trigger_keywords:
  - ad copy
  - texte pub
  - texte publicitaire
  - annonce
  - copy
  - ecrire annonce
  - pub google
  - pub facebook
related_skills:
  - google-campaign
  - meta-campaign
  - positioning
  - repurpose
  - brief
---

# Ad Copy - Textes Publicitaires

Ecrire des textes optimises pour Google Ads et Meta Ads.

## Quand activer

- L'utilisateur tape `/ad-copy`
- L'utilisateur demande d'ecrire des textes publicitaires

## Pre-requis

```
1. Lire memory/identity/persona.md -> nom, entreprise
2. Lire memory/identity/offer.md -> positionnement, proposition de valeur
3. Lire memory/identity/icp.md -> audience cible, douleurs
4. Lire memory/identity/brand.md -> ton de la marque
```

## Workflow

### Etape 1 : Briefing

```
"Pour quel canal tu veux des textes pub ?

a) Google Ads (Search)
b) Meta Ads (Facebook / Instagram)
c) Les deux
d) LinkedIn Ads

Quel est l'objectif de la campagne ?
a) Generer des leads (formulaire, demo, call)
b) Vendre un produit/service
c) Gagner en visibilite (trafic)
d) Promouvoir un contenu (webinar, article, ebook)"
```

### Etape 2 : Generer les textes

**GOOGLE ADS (Search) :**

Limites strictes :
- Headline 1 : 30 caracteres max
- Headline 2 : 30 caracteres max
- Headline 3 : 30 caracteres max
- Description 1 : 90 caracteres max
- Description 2 : 90 caracteres max
- Display URL path : 15 car. x 2

```
Generer 3-5 variantes :

VARIANTE A (Benefice direct) :
H1: [Benefice principal] (XX car.)
H2: [Pour qui] (XX car.)
H3: [Preuve sociale] (XX car.)
D1: [Developpement benefice + CTA] (XX car.)
D2: [Differenciation + urgence] (XX car.)
Path: /[mot-cle]/[action]

VARIANTE B (Probleme-solution) :
H1: [Probleme du client] (XX car.)
H2: [Solution] (XX car.)
H3: [CTA] (XX car.)
D1: [Comment ca marche + resultat] (XX car.)
D2: [Garantie ou offre] (XX car.)
```

**META ADS (Facebook/Instagram) :**

Limites recommandees :
- Primary text : 125 caracteres (visible avant "voir plus")
- Headline : 40 caracteres
- Description : 30 caracteres
- CTA button : choix parmi les options Meta

```
Generer 3-5 variantes :

VARIANTE A (Story) :
Primary: "[Accroche personnelle + probleme + solution]" (XX car.)
Headline: "[Benefice cle]" (XX car.)
Description: "[Urgence/offre]" (XX car.)
CTA: [Learn More / Sign Up / Get Offer / Book Now]

VARIANTE B (Social proof) :
Primary: "[Chiffre/temoignage + resultat]" (XX car.)
Headline: "[Proposition de valeur]" (XX car.)
Description: "[Action]" (XX car.)
CTA: [...]
```

### Etape 3 : Afficher et valider

```
"Voici tes textes pub :

=== GOOGLE ADS ===
[Tableau des variantes avec compteur de caracteres]

=== META ADS ===
[Tableau des variantes avec compteur de caracteres]

Chaque variante respecte les limites de caracteres.

Tu veux :
a) Valider et utiliser pour une campagne
b) Modifier une variante
c) Generer plus de variantes
d) Adapter pour un autre canal"
```

### Etape 4 : Sauvegarder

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

### Etape 5 : Suite

```
"Textes prets ! Pour les utiliser :

- /google-campaign : creer la campagne Google Ads avec ces textes
- /meta-campaign : creer la campagne Meta avec ces textes
- /visuel : generer les visuels qui accompagnent ces textes
- /brief : definir le brief creatif visuel"
```

## Formules d'ad copy efficaces

### AIDA (Attention, Interet, Desir, Action)
- Attention : hook choc ou question
- Interet : developpement du probleme
- Desir : solution + preuve
- Action : CTA clair

### PAS (Problem, Agitate, Solution)
- Problem : identifier la douleur
- Agitate : amplifier les consequences
- Solution : presenter l'offre

### BAB (Before, After, Bridge)
- Before : situation actuelle (douleur)
- After : situation desiree (resultat)
- Bridge : comment y arriver (ton offre)

## Regles

- TOUJOURS respecter les limites de caracteres (afficher le compteur)
- TOUJOURS generer au moins 3 variantes pour A/B test
- TOUJOURS inclure un CTA clair dans chaque variante
- NE PAS utiliser de spam words (gratuit, urgent, incroyable, sans effort)
- NE PAS faire de fausses promesses ou de claims non verifiables
- TOUJOURS adapter le ton au canal (Google = direct, Meta = storytelling)
- TOUJOURS baser les textes sur le positionnement de offer.md
