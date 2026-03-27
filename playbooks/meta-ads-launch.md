# Playbook : Meta Ads Launch

> De zero a une campagne Facebook/Instagram qui genere des leads.

## Vue d'ensemble

```
/icp → /brief → /visuel-batch → /meta-targeting → /meta-campaign → /meta-perf
```

**Duree** : 3-4h pour le setup initial
**Frequence** : Lancement unique, puis optimisation hebdomadaire
**Objectif** : Premiere campagne Meta Ads rentable

## Pre-requis

- Meta Ads connecte (`/meta-ads-setup`)
- ICP defini (`memory/identity/icp.md`)
- Landing page prete (URL de destination)
- Pixel Meta installe (recommande, pas obligatoire)

## Etapes

### 1. Definir le client ideal (`/icp`)
- Qui est le client ? Demographics, interets, comportements
- Quels problemes il a ? Quels resultats il veut ?
- Ou est-il actif (Facebook, Instagram, les deux) ?

### 2. Definir l'identite visuelle (`/brief`)
- Couleurs de marque, style graphique
- Ton de communication
- Elements visuels recurrents

### 3. Generer les visuels (`/visuel-batch`)
- 3-5 variantes visuelles
- Formats : square (1080x1080) pour le feed, story (1080x1920) pour les stories
- Mix de styles : photorealiste, graphique, minimaliste

### 4. Ecrire les textes (`/ad-copy`)
- Canal : Meta Ads
- 3-5 variantes de texte
- Primary text (125 car.), headline (40 car.), description (30 car.)

### 5. Definir les audiences (`/meta-targeting`)
- 2-3 audiences a tester
- Lookalike (si donnees), interets, broad
- Exclusions (clients existants)

### 6. Creer la campagne (`/meta-campaign`)
- Objectif : LEADS ou TRAFFIC
- Budget : 10-20 EUR/jour pour commencer
- Structure : 1 campagne, 2-3 ad sets (audiences), 3 ads par ad set
- Creer en mode PAUSE, verifier, puis activer

### 7. Analyser les performances (`/meta-perf`)
- ATTENDRE 5-7 jours (learning phase)
- Verifier CTR, CPM, CPC, frequence, conversions
- Identifier meilleure audience et meilleure creative

### 8. Tester et iterer (`/meta-creative-test`)
- Garder la meilleure creative
- Tester de nouvelles variantes basees sur le gagnant
- Cycle : tester → mesurer → iterer

## Budget recommande

| Phase | Budget/jour | Duree | Total |
|-------|------------|-------|-------|
| Test initial | 10-15 EUR | 2 semaines | 140-210 EUR |
| Validation | 15-30 EUR | 2 semaines | 210-420 EUR |
| Scale | 30-100 EUR | Continu | Variable |

## Timeline

| Jour | Action |
|------|--------|
| J-2 | `/icp` + `/brief` |
| J-1 | `/visuel-batch` + `/ad-copy` + `/meta-targeting` |
| J0 | `/meta-campaign` -> lancement |
| J1-J3 | Learning phase Meta (ne rien toucher) |
| J5-J7 | `/meta-perf` - premiere analyse |
| J7 | Couper la pire audience, augmenter la meilleure |
| J10 | `/meta-creative-test` - tester de nouvelles creatives |
| J14 | `/meta-perf` - deuxieme analyse complete |
| J14 | Decider : scaler, pivoter, ou arreter |
| Hebdo | `/meta-perf` + rafraichir creatives si frequence > 3 |

## Metriques cibles

| Metrique | Objectif debutant | Objectif avance |
|----------|------------------|-----------------|
| CTR (lien) | > 1% | > 2% |
| CPC | < 2 EUR | < 0.80 EUR |
| CPM | < 15 EUR | < 8 EUR |
| Frequence | < 3 | < 2 |
| Cout/lead | < 20 EUR | < 10 EUR |
| ROAS | > 1.5x | > 3x |

## Erreurs courantes

1. **Budget trop dilue** -> max 3 audiences en test. Concentrer le budget.
2. **Pas assez de creatives** -> minimum 3 variantes. Meta optimise vers la meilleure.
3. **Modifier pendant la learning phase** -> attendre 3-5 jours et ~50 conversions.
4. **Ignorer la frequence** -> au-dessus de 3, l'audience est saturee. Rafraichir.
5. **Mauvais objectif de campagne** -> LEADS pour des leads, pas TRAFFIC (sinon Meta optimise pour les clics, pas les conversions).
6. **Pas de Pixel** -> sans tracking, impossible d'optimiser pour les conversions.
7. **Visuels generiques** -> tester des angles differents, pas juste des couleurs differentes.

## Apres le lancement

- `/meta-perf` chaque semaine
- `/meta-creative-test` toutes les 2 semaines (rafraichir les creatives)
- `/visuel-batch` chaque mois (nouveaux visuels)
- `/report` pour le rapport cross-canal mensuel
