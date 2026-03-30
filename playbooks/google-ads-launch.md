# Playbook : Google Ads Launch

> De zero a une campagne Google Ads qui généré des leads.

## Vue d'ensemble

```
/icp → /google-keywords → /ad-copy → /google-campaign → /google-perf
```

**Durée** : 2-3h pour le setup initial
**Fréquence** : Lancement unique, puis optimisation hebdomadaire
**Objectif** : Première campagne Google Ads rentable

## Prérequis

- Google Ads connecté (`/google-ads-setup`)
- ICP défini (`memory/identity/persona.md (section Client Ideal)`)
- Landing page prête (URL de destination)

## Étapes

### 1. Définir le client ideal (`/icp`)
- Qui est le client ? Quel problème il a ?
- Quels mots utiliserait-il pour chercher une solution sur Google ?
- Zone geographique cible

### 2. Rechercher les mots-clés (`/google-keywords`)
- Générer 4 categories : intention d'achat, problème, comparaison, marque
- Analyser volume, concurrence, CPC estime
- Regrouper en 2-3 groupes d'annonces
- Définir les mots-clés négatifs

### 3. Écrire les annonces (`/ad-copy`)
- Choisir canal : Google Ads (Search)
- 3-5 variantes par groupe d'annonces
- Respecter les limites : H1-H3 (30 car.), D1-D2 (90 car.)
- Formules AIDA, PAS, ou BAB

### 4. Créer la campagne (`/google-campaign`)
- Type : Search
- Budget : 10-30 EUR/jour pour démarrer
- Stratégie d'enchères : Maximize Clicks (debut) ou Maximize Conversions (si tracking)
- Associer mots-clés + annonces + landing page
- Logger dans Airtable (table Campagnes Ads)

### 5. Analyser les performances (`/google-perf`)
- ATTENDRE 5-7 jours avant la première analyse
- Vérifier CTR, CPC, conversions
- Identifier top performers et gaspilleurs

### 6. Optimiser (`/google-optimize`)
- Ajouter les mots-clés négatifs identifies
- Pauser les mots-clés non performants
- Reequilibrer les budgets
- Créer de nouvelles variantes d'annonces

## Budget recommandé

| Phase | Budget/jour | Durée | Total |
|-------|------------|-------|-------|
| Test initial | 10-15 EUR | 2 semaines | 140-210 EUR |
| Validation | 15-30 EUR | 2 semaines | 210-420 EUR |
| Scale | 30+ EUR | Continu | Variable |

## Timeline

| Jour | Action |
|------|--------|
| J0 | `/icp` + `/google-keywords` |
| J0 | `/ad-copy` + `/google-campaign` |
| J1-J2 | Période d'apprentissage Google (ne rien toucher) |
| J5-J7 | `/google-perf` - première analyse |
| J7 | `/google-optimize` - premiers ajustements |
| J14 | `/google-perf` - deuxieme analyse |
| J14 | Decider : scaler, pivoter, ou arreter |
| Hebdo | `/google-perf` + `/google-optimize` |

## Métriques cibles

| Métrique | Objectif debutant | Objectif avance |
|----------|------------------|-----------------|
| CTR | > 3% | > 5% |
| CPC | < 3 EUR | < 1.50 EUR |
| Taux conversion | > 2% | > 5% |
| Coût/lead | < 30 EUR | < 15 EUR |

## Erreurs courantes

1. **Trop de mots-clés broad** -> bruit et gaspillage. Utiliser Phrase match.
2. **Pas de mots-clés négatifs** -> payer pour des clics non pertinents.
3. **Une seule annonce par groupe** -> pas d'A/B test possible.
4. **Modifier la campagne en J1-J2** -> perturbe l'apprentissage Google.
5. **Budget trop faible** -> pas assez de donnees pour optimiser.
6. **Pas de tracking conversions** -> impossible de mesurer le ROI.
7. **Landing page = page d'accueil** -> toujours une page dediee.

## Apres le lancement

- `/google-perf` chaque semaine
- `/google-optimize` toutes les 2 semaines
- `/ad-copy` pour nouvelles variantes chaque mois
- `/report` pour le rapport cross-canal mensuel
