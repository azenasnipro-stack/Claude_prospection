# Playbook : Meta Ads Launch

> De zero a une campagne Facebook/Instagram qui généré des leads.

## Vue d'ensemble

```
/icp → /brief → /visuel-batch → /meta-targeting → /meta-campaign → /meta-perf
```

**Durée** : 3-4h pour le setup initial
**Fréquence** : Lancement unique, puis optimisation hebdomadaire
**Objectif** : Première campagne Meta Ads rentable

## Prérequis

- Meta Ads connecté (`/meta-ads-setup`)
- ICP défini (`memory/identity/persona.md (section Client Ideal)`)
- Landing page prête (URL de destination)
- Pixel Meta installé (recommandé, pas obligatoire)

## Étapes

### 1. Définir le client ideal (`/icp`)
- Qui est le client ? Demographics, intérêts, comportements
- Quels problèmes il a ? Quels résultats il veut ?
- Ou est-il actif (Facebook, Instagram, les deux) ?

### 2. Définir l'identité visuelle (`/brief`)
- Couleurs de marque, style graphique
- Ton de communication
- Éléments visuels récurrents

### 3. Générer les visuels (`/visuel-batch`)
- 3-5 variantes visuelles
- Formats : square (1080x1080) pour le feed, story (1080x1920) pour les stories
- Mix de styles : photorealiste, graphique, minimaliste

### 4. Écrire les textes (`/ad-copy`)
- Canal : Meta Ads
- 3-5 variantes de texte
- Primary text (125 car.), headline (40 car.), description (30 car.)

### 5. Définir les audiences (`/meta-targeting`)
- 2-3 audiences à tester
- Lookalike (si donnees), intérêts, broad
- Exclusions (clients existants)

### 6. Créer la campagne (`/meta-campaign`)
- Objectif : LEADS ou TRAFFIC
- Budget : 10-20 EUR/jour pour commencer
- Structure : 1 campagne, 2-3 ad sets (audiences), 3 ads par ad set
- Créer en mode PAUSE, vérifier, puis activer

### 7. Analyser les performances (`/meta-perf`)
- ATTENDRE 5-7 jours (learning phase)
- Vérifier CTR, CPM, CPC, fréquence, conversions
- Identifier meilleure audience et meilleure créative

### 8. Tester et itérer (`/meta-creative-test`)
- Garder la meilleure créative
- Tester de nouvelles variantes basées sur le gagnant
- Cycle : tester → mesurer → itérer

## Budget recommandé

| Phase | Budget/jour | Durée | Total |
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
| J5-J7 | `/meta-perf` - première analyse |
| J7 | Couper la pire audience, augmenter la meilleure |
| J10 | `/meta-creative-test` - tester de nouvelles créatives |
| J14 | `/meta-perf` - deuxieme analyse complete |
| J14 | Decider : scaler, pivoter, ou arreter |
| Hebdo | `/meta-perf` + rafraichir créatives si fréquence > 3 |

## Métriques cibles

| Métrique | Objectif debutant | Objectif avance |
|----------|------------------|-----------------|
| CTR (lien) | > 1% | > 2% |
| CPC | < 2 EUR | < 0.80 EUR |
| CPM | < 15 EUR | < 8 EUR |
| Fréquence | < 3 | < 2 |
| Coût/lead | < 20 EUR | < 10 EUR |
| ROAS | > 1.5x | > 3x |

## Erreurs courantes

1. **Budget trop dilue** -> max 3 audiences en test. Concentrer le budget.
2. **Pas assez de créatives** -> minimum 3 variantes. Meta optimisé vers la meilleure.
3. **Modifier pendant la learning phase** -> attendre 3-5 jours et ~50 conversions.
4. **Ignorer la fréquence** -> au-dessus de 3, l'audience est saturee. Rafraichir.
5. **Mauvais objectif de campagne** -> LEADS pour des leads, pas TRAFFIC (sinon Meta optimisé pour les clics, pas les conversions).
6. **Pas de Pixel** -> sans tracking, impossible d'optimiser pour les conversions.
7. **Visuels génériques** -> tester des angles différents, pas juste des couleurs différentes.

## Apres le lancement

- `/meta-perf` chaque semaine
- `/meta-creative-test` toutes les 2 semaines (rafraichir les créatives)
- `/visuel-batch` chaque mois (nouveaux visuels)
- `/report` pour le rapport cross-canal mensuel
