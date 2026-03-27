---
name: repurpose
description: Transformer un contenu existant en plusieurs formats. Post LinkedIn vers carrousel, email, ad copy, thread, script video.
trigger_keywords:
  - repurpose
  - transformer
  - recycler
  - adapter
  - reformater
  - multi-format
  - reutiliser
related_skills:
  - post
  - carousel
  - ad-copy
  - cold-email
  - content-plan
---

# Repurpose - Multi-Format

Transformer un contenu existant en plusieurs formats.

## Quand activer

- L'utilisateur tape `/repurpose`
- L'utilisateur veut transformer un contenu existant

## Workflow

### Etape 1 : Source du contenu

```
"Quel contenu tu veux transformer ?

a) Un post LinkedIn existant (colle-le ou donne le titre)
b) Un article ou un texte long
c) Un contenu du CRM (je vais chercher dans ta table Contenu)
d) Une idee brute (je la developpe d'abord)"
```

### Etape 2 : Formats de sortie

```
"En quoi tu veux le transformer ?

a) Carrousel LinkedIn (8-12 slides)
b) Email pour ma liste
c) Ad copy (Google Ads + Meta Ads)
d) Thread LinkedIn (serie de commentaires)
e) Script video court (60-90 secondes)
f) Tout ! (je genere tous les formats)

Tu peux en choisir plusieurs."
```

### Etape 3 : Transformer

Pour chaque format choisi :

**Post -> Carrousel :**
```
1. Extraire les points cles du post
2. 1 point = 1 slide
3. Ajouter cover (hook) et CTA (derniere slide)
4. Adapter le wording (plus court, plus visuel)
```

**Post -> Email :**
```
1. Garder le hook comme sujet d'email
2. Developper le corps avec plus de contexte
3. Ajouter un CTA direct (repondre, cliquer, s'inscrire)
4. Ton plus intime que LinkedIn
```

**Post -> Ad Copy :**
```
1. Extraire le benefice principal
2. Version Google Ads : Headline (30 car.) + Description (90 car.)
3. Version Meta Ads : Primary text (125 car.) + Headline (40 car.) + Description (30 car.)
4. Plusieurs variantes pour A/B test
```

**Post -> Script video :**
```
1. Hook (5 sec) : phrase d'accroche
2. Probleme (10 sec) : pourquoi c'est important
3. Solution (30 sec) : les points cles
4. CTA (10 sec) : ce que le viewer doit faire
Total : 60-90 secondes
```

### Etape 4 : Livrer

```
"Voici ton contenu transforme en [N] formats :

=== CARROUSEL ([X] slides) ===
[Script slide par slide]

=== EMAIL ===
Sujet : [sujet]
[Corps]

=== AD COPY ===
Google : [headline] | [description]
Meta : [primary text] | [headline] | [description]

=== SCRIPT VIDEO (90 sec) ===
[Script avec timecodes]

Tu veux :
a) Sauvegarder tout dans le CRM
b) Modifier un format specifique
c) Generer les visuels pour le carrousel (/visuel-batch)
d) Lancer la campagne pub avec l'ad copy (/google-campaign ou /meta-campaign)"
```

## Regles

- TOUJOURS adapter le ton au format (LinkedIn = pro, email = intime, ad = direct)
- TOUJOURS raccourcir pour les ads (respecter les limites de caracteres)
- NE PAS juste copier-coller entre formats - ADAPTER
- TOUJOURS garder le message central identique a travers les formats
- Proposer de sauvegarder chaque format dans la table Contenu
