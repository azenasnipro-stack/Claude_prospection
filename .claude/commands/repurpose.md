---
description: Transformer un contenu existant en plusieurs formats. Post LinkedIn vers carrousel, email, ad copy, thread.
---
# Repurpose - Multi-Format

Transformer un contenu existant en plusieurs formats.

## Quand activer

- L'utilisateur tape `/repurpose`
- L'utilisateur veut transformer un contenu existant

## Workflow

### Étape 1 : Source du contenu

```
"Quel contenu tu veux transformer ?

a) Un post LinkedIn existant (colle-le ou donne le titre)
b) Un article ou un texte long
c) Un contenu du CRM (je vais chercher dans ta table Contenu)
d) Une idée brute (je la développe d'abord)"
```

### Étape 2 : Formats de sortie

```
"En quoi tu veux le transformer ?

a) Carrousel LinkedIn (8-12 slides)
b) Email pour ma liste
c) Ad copy (Google Ads + Meta Ads)
d) Thread LinkedIn (série de commentaires)
e) Tout ! (je génère tous les formats)

Tu peux en choisir plusieurs."
```

### Étape 3 : Transformer

Pour chaque format choisi :

**Post -> Carrousel :**
```
1. Extraire les points clés du post
2. 1 point = 1 slide
3. Ajouter cover (hook) et CTA (dernière slide)
4. Adapter le wording (plus court, plus visuel)
```

**Post -> Email :**
```
1. Garder le hook comme sujet d'email
2. Développer le corps avec plus de contexte
3. Ajouter un CTA direct (répondre, cliquer, s'inscrire)
4. Ton plus intime que LinkedIn
```

**Post -> Ad Copy :**
```
1. Extraire le bénéfice principal
2. Version Google Ads : Headline (30 car.) + Description (90 car.)
3. Version Meta Ads : Primary text (125 car.) + Headline (40 car.) + Description (30 car.)
4. Plusieurs variantes pour A/B test
```

### Étape 4 : Livrer

```
"Voici ton contenu transformé en [N] formats :

=== CARROUSEL ([X] slides) ===
[Script slide par slide]

=== EMAIL ===
Sujet : [sujet]
[Corps]

=== AD COPY ===
Google : [headline] | [description]
Meta : [primary text] | [headline] | [description]

Tu veux :
a) Sauvegarder tout dans le CRM
b) Modifier un format spécifique
c) Générer les visuels pour le carrousel (/visuel-batch)
d) Lancer la campagne pub avec l'ad copy (/google-campaign ou /meta-campaign)"
```

## Règles

- TOUJOURS adapter le ton au format (LinkedIn = pro, email = intime, ad = direct)
- TOUJOURS raccourcir pour les ads (respecter les limites de caractères)
- NE PAS juste copier-coller entre formats - ADAPTER
- TOUJOURS garder le message central identique à travers les formats
- Proposer de sauvegarder chaque format dans la table Contenu
