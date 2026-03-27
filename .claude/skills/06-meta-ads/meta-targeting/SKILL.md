---
name: meta-targeting
description: Definir les audiences Meta Ads. Custom audiences, lookalike, interets, demographics. Strategie d'audiences pour Facebook et Instagram.
trigger_keywords:
  - meta targeting
  - audience meta
  - audience facebook
  - ciblage meta
  - ciblage facebook
  - lookalike
  - custom audience
related_skills:
  - meta-campaign
  - meta-perf
  - icp
  - meta-creative-test
---

# Meta Targeting - Definition des audiences

Definir et optimiser les audiences pour Meta Ads.

## Quand activer

- L'utilisateur tape `/meta-targeting`
- L'utilisateur veut definir ou modifier ses audiences Meta

## Pre-requis

```
1. Verifier Meta Ads connecte
   Si erreur -> "Meta Ads n'est pas connecte. Lance /meta-ads-setup d'abord."

2. Lire memory/identity/icp.md -> profil client ideal
3. Lire memory/operational/ads-config.md -> Ad Account ID, Pixel ID
```

## Workflow

### Etape 1 : Strategie d'audience

```
"On va definir tes audiences Meta Ads.

Question 1 : As-tu deja des donnees clients ?
a) Oui, j'ai une liste d'emails clients
b) Oui, j'ai un Pixel Meta avec du trafic
c) Non, je pars de zero

Question 2 : Quel est ton objectif ?
a) Trouver de nouveaux clients similaires a mes clients actuels
b) Cibler des personnes par centres d'interet
c) Retargeter les visiteurs de mon site
d) Tester plusieurs audiences pour trouver la meilleure"
```

### Etape 2 : Construire les audiences

**STRATEGIE RECOMMANDEE (3 audiences a tester) :**

```
AUDIENCE 1 - LOOKALIKE (si donnees disponibles) :
Source : Liste clients ou Pixel (visiteurs du site)
Taille : 1% (la plus precise)
Pays : [zone geo]
Taille estimee : ~[X] personnes

AUDIENCE 2 - INTERETS :
Localisation : [zone geo]
Age : [min]-[max]
Genre : [Tous / specifique]
Interets : [liste basee sur l'ICP]
  - Interet 1 : [nom] (~[X]M personnes)
  - Interet 2 : [nom] (~[X]M personnes)
  - Comportements : [ex: proprietaires d'entreprise, acheteurs en ligne]
Exclusions : [interets non pertinents]
Taille estimee : ~[X] personnes

AUDIENCE 3 - BROAD (pour laisser Meta optimiser) :
Localisation : [zone geo]
Age : [min]-[max]
Genre : [Tous / specifique]
Pas d'interets (Meta utilise l'algorithme)
Taille estimee : ~[X]M personnes
Note : fonctionne bien avec un Pixel actif et un bon creative
```

### Etape 3 : Rechercher les interets

Utiliser le MCP Meta Ads pour trouver les interets pertinents :

```
mcp__meta-ads__search_targeting(query="[terme lie a l'ICP]")
mcp__meta-ads__get_targeting_options(...)
```

Presenter les resultats :

```
"Voici les interets pertinents trouves :

INTERETS DIRECTS (lies a ton offre) :
| Interet | Audience | Pertinence |
|---------|----------|------------|
| [interet 1] | ~[X]M | Haute |
| [interet 2] | ~[X]M | Haute |

INTERETS ADJACENTS (lies au profil) :
| Interet | Audience | Pertinence |
|---------|----------|------------|
| [interet 3] | ~[X]M | Moyenne |
| [interet 4] | ~[X]M | Moyenne |

COMPORTEMENTS :
| Comportement | Audience |
|-------------|----------|
| Proprietaires PME | ~[X]M |
| Acheteurs en ligne | ~[X]M |

Je recommande de combiner [interet 1] + [interet 2] + [comportement 1]
pour une audience de ~[X] personnes."
```

### Etape 4 : Custom Audiences (si donnees disponibles)

```
TYPE A - LISTE CLIENTS :
"Telecharge ta liste d'emails clients dans Meta Business Manager :
1. Va dans Audiences (https://business.facebook.com/adsmanager/audiences)
2. Cree une Custom Audience > Liste de clients
3. Telecharge ton fichier CSV (minimum 100 emails pour etre utile)
4. Meta matche ~30-70% des emails avec des profils

Ensuite on creera une Lookalike basee sur cette liste."

TYPE B - PIXEL (visiteurs du site) :
"Avec ton Pixel, on peut creer :
- Visiteurs 30 derniers jours (chaud)
- Visiteurs 90 derniers jours (tiede)
- Visiteurs page specifique (tres cible)
- Visiteurs qui ont converti (pour lookalike)

Quelle audience Pixel tu veux creer ?"

TYPE C - ENGAGEMENT :
"On peut aussi cibler les gens qui ont interagi avec toi :
- Interactions avec ta page Facebook
- Interactions avec ton profil Instagram
- Personnes qui ont vu tes videos
- Personnes qui ont ouvert un formulaire Lead
"
```

### Etape 5 : Lookalike Audiences

```
"Une Lookalike prend ta meilleure audience et trouve des personnes similaires.

SOURCE : [Custom Audience choisie]
PAYS : [zone geo]

TAILLES RECOMMANDEES :
- 1% : La plus precise (~[X] personnes) -> Recommande pour commencer
- 2% : Plus large mais bonne qualite
- 5% : Pour scaler (apres avoir valide le 1%)

On cree quelle taille ?"
```

### Etape 6 : Resume et exclusions

```
"Voici tes audiences finales :

| # | Nom | Type | Taille | Budget suggere |
|---|-----|------|--------|---------------|
| 1 | [nom] | Lookalike 1% | ~[X] | [X] EUR/jour |
| 2 | [nom] | Interets | ~[X] | [X] EUR/jour |
| 3 | [nom] | Broad | ~[X]M | [X] EUR/jour |

EXCLUSIONS (a appliquer a toutes les audiences) :
- Clients existants (Custom Audience)
- Personnes deja converties (Pixel event)
- [Autres exclusions pertinentes]

STRATEGIE DE TEST :
- Semaine 1-2 : Tester les 3 audiences avec le meme budget
- Semaine 3 : Doubler le budget de la meilleure audience
- Semaine 4 : Couper l'audience la moins performante

Tu veux utiliser ces audiences pour creer une campagne ?"
```

### Etape 7 : Suite

```
"Audiences pretes !

Prochaines etapes :
- /meta-campaign : creer la campagne avec ces audiences
- /visuel : generer les visuels publicitaires
- /ad-copy : ecrire les textes des annonces
- /meta-perf : analyser les performances par audience"
```

## Regles

- TOUJOURS proposer minimum 2-3 audiences a tester
- TOUJOURS inclure des exclusions (eviter de payer pour des clients existants)
- TOUJOURS recommander une Lookalike 1% en premier
- TOUJOURS expliquer la taille d'audience recommandee (pas trop petite < 10K, pas trop large > 10M pour un debut)
- NE PAS mixer trop d'interets dans une meme audience (max 5-7)
- TOUJOURS proposer une strategie de test (A/B test d'audiences)
- Si pas de donnees clients : commencer par les interets, puis creer des lookalike a partir des conversions
- Le broad targeting fonctionne bien si le Pixel a assez de donnees (> 1000 events)
