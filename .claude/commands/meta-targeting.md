---
description: Définir les audiences Meta Ads. Custom audiences, lookalike, intérêts, demographics. Stratégie d'audiences pour Facebook et Instagram.
---
# Meta Targeting - Définition des audiences

Définir et optimiser les audiences pour Meta Ads.

## Quand activer

- L'utilisateur tape `/meta-targeting`
- L'utilisateur veut définir ou modifier ses audiences Meta

## Prérequis

```
1. Vérifier Meta Ads connecté
   Si erreur -> "Meta Ads n'est pas connecté. Lance /meta-ads-setup d'abord."

2. Lire memory/identity/persona.md (section Client Idéal) -> profil client idéal
3. Lire memory/operational/ads-config.md -> Ad Account ID, Pixel ID
```

## Workflow

### Étape 1 : Stratégie d'audience

```
"On va définir tes audiences Meta Ads.

Question 1 : As-tu déjà des données clients ?
a) Oui, j'ai une liste d'emails clients
b) Oui, j'ai un Pixel Meta avec du trafic
c) Non, je pars de zéro

Question 2 : Quel est ton objectif ?
a) Trouver de nouveaux clients similaires à mes clients actuels
b) Cibler des personnes par centres d'intérêt
c) Retargeter les visiteurs de mon site
d) Tester plusieurs audiences pour trouver la meilleure"
```

### Étape 2 : Construire les audiences

**STRATÉGIE RECOMMANDÉE (3 audiences à tester) :**

```
AUDIENCE 1 - LOOKALIKE (si données disponibles) :
Source : Liste clients ou Pixel (visiteurs du site)
Taille : 1% (la plus précise)
Pays : [zone géo]
Taille estimée : ~[X] personnes

AUDIENCE 2 - INTÉRÊTS :
Localisation : [zone géo]
Âge : [min]-[max]
Genre : [Tous / spécifique]
Intérêts : [liste basée sur l'ICP]
  - Intérêt 1 : [nom] (~[X]M personnes)
  - Intérêt 2 : [nom] (~[X]M personnes)
  - Comportements : [ex: propriétaires d'entreprise, acheteurs en ligne]
Exclusions : [intérêts non pertinents]
Taille estimée : ~[X] personnes

AUDIENCE 3 - BROAD (pour laisser Meta optimiser) :
Localisation : [zone géo]
Âge : [min]-[max]
Genre : [Tous / spécifique]
Pas d'intérêts (Meta utilise l'algorithme)
Taille estimée : ~[X]M personnes
Note : fonctionne bien avec un Pixel actif et un bon créative
```

### Étape 3 : Rechercher les intérêts

Utiliser le MCP Meta Ads pour trouver les intérêts pertinents :

```
mcp__meta-ads__search_targeting(query="[terme lié à l'ICP]")
mcp__meta-ads__get_targeting_options(...)
```

Présenter les résultats :

```
"Voici les intérêts pertinents trouvés :

INTÉRÊTS DIRECTS (liés à ton offre) :
| Intérêt | Audience | Pertinence |
|---------|----------|------------|
| [intérêt 1] | ~[X]M | Haute |
| [intérêt 2] | ~[X]M | Haute |

INTÉRÊTS ADJACENTS (liés au profil) :
| Intérêt | Audience | Pertinence |
|---------|----------|------------|
| [intérêt 3] | ~[X]M | Moyenne |
| [intérêt 4] | ~[X]M | Moyenne |

COMPORTEMENTS :
| Comportement | Audience |
|-------------|----------|
| Propriétaires PME | ~[X]M |
| Acheteurs en ligne | ~[X]M |

Je recommande de combiner [intérêt 1] + [intérêt 2] + [comportement 1]
pour une audience de ~[X] personnes."
```

### Étape 4 : Custom Audiences (si données disponibles)

```
TYPE A - LISTE CLIENTS :
"Télécharge ta liste d'emails clients dans Meta Business Manager :
1. Va dans Audiences (https://business.facebook.com/adsmanager/audiences)
2. Crée une Custom Audience > Liste de clients
3. Télécharge ton fichier CSV (minimum 100 emails pour être utile)
4. Meta matche ~30-70% des emails avec des profils

Ensuite on créera une Lookalike basée sur cette liste."

TYPE B - PIXEL (visiteurs du site) :
"Avec ton Pixel, on peut créer :
- Visiteurs 30 derniers jours (chaud)
- Visiteurs 90 derniers jours (tiède)
- Visiteurs page spécifique (très ciblé)
- Visiteurs qui ont converti (pour lookalike)

Quelle audience Pixel tu veux créer ?"

TYPE C - ENGAGEMENT :
"On peut aussi cibler les gens qui ont interagi avec toi :
- Interactions avec ta page Facebook
- Interactions avec ton profil Instagram
- Personnes qui ont vu tes vidéos
- Personnes qui ont ouvert un formulaire Lead
"
```

### Étape 5 : Lookalike Audiences

```
"Une Lookalike prend ta meilleure audience et trouve des personnes similaires.

SOURCE : [Custom Audience choisie]
PAYS : [zone géo]

TAILLES RECOMMANDÉES :
- 1% : La plus précise (~[X] personnes) -> Recommandé pour commencer
- 2% : Plus large mais bonne qualité
- 5% : Pour scaler (après avoir validé le 1%)

On crée quelle taille ?"
```

### Étape 6 : Résumé et exclusions

```
"Voici tes audiences finales :

| # | Nom | Type | Taille | Budget suggéré |
|---|-----|------|--------|---------------|
| 1 | [nom] | Lookalike 1% | ~[X] | [X] EUR/jour |
| 2 | [nom] | Intérêts | ~[X] | [X] EUR/jour |
| 3 | [nom] | Broad | ~[X]M | [X] EUR/jour |

EXCLUSIONS (à appliquer à toutes les audiences) :
- Clients existants (Custom Audience)
- Personnes déjà converties (Pixel event)
- [Autres exclusions pertinentes]

STRATÉGIE DE TEST :
- Semaine 1-2 : Tester les 3 audiences avec le même budget
- Semaine 3 : Doubler le budget de la meilleure audience
- Semaine 4 : Couper l'audience la moins performante

Tu veux utiliser ces audiences pour créer une campagne ?"
```

### Étape 7 : Suite

```
"Audiences prêtes !

Prochaines étapes :
- /meta-campaign : créer la campagne avec ces audiences
- /visuel : générer les visuels publicitaires
- /ad-copy : écrire les textes des annonces
- /meta-perf : analyser les performances par audience"
```

## Règles

- TOUJOURS proposer minimum 2-3 audiences à tester
- TOUJOURS inclure des exclusions (éviter de payer pour des clients existants)
- TOUJOURS recommander une Lookalike 1% en premier
- TOUJOURS expliquer la taille d'audience recommandée (pas trop petite < 10K, pas trop large > 10M pour un début)
- NE PAS mixer trop d'intérêts dans une même audience (max 5-7)
- TOUJOURS proposer une stratégie de test (A/B test d'audiences)
- Si pas de données clients : commencer par les intérêts, puis créer des lookalike à partir des conversions
- Le broad targeting fonctionne bien si le Pixel a assez de données (> 1000 events)
