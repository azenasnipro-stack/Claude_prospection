# Playbook : Creative Production

> Du brief créatif a des visuels publicitaires testes et optimisés.

## Vue d'ensemble

```
/brief → /ad-copy → /visuel-batch → /gallery → /meta-creative-test
```

**Durée** : 2-3h pour une production complete
**Fréquence** : Toutes les 2-4 semaines (rafraichir les créatives)
**Objectif** : Produire des visuels performants pour les campagnes pub

## Prérequis

- ICP défini (`memory/identity/persona.md (section Client Ideal)`)
- OpenRouter configure (`OPENROUTER_API_KEY`) - gratuit avec Gemini Flash
- Airtable configure (`memory/operational/config.md`)
- Meta Ads connecté (si tu veux tester les créatives en live)

## Étapes

### 1. Définir l'identité visuelle (`/brief`)
- Couleurs de marque, style graphique, ton
- Éléments récurrents et elements à éviter
- Sauvegardé dans `brand.md` pour enrichissement automatique des prompts

### 2. Écrire les textes publicitaires (`/ad-copy`)
- Canal : Meta Ads (ou Google Ads)
- 3-5 variantes de texte
- Primary text, headline, description
- Angles : bénéfice, problème-solution, social proof, urgence, story

### 3. Générer les visuels (`/visuel-batch`)
- Définir le prompt de base (lie a l'offre et l'ICP)
- Matrice : 2 modèles x 2 formats x 3 variations = 12 visuels
- Gratuit avec Gemini Flash, ou Gemini Pro pour une qualite superieure
- Enrichissement automatique avec le brief créatif

### 4. Trier et valider (`/gallery`)
- Passer en revue chaque visuel
- Valider les meilleurs, rejeter les moins bons
- Exporter les visuels valides
- Taux de validation cible : 40-60%

### 5. Tester en conditions reelles (`/meta-creative-test`)
- Déployer 3-5 visuels valides dans un test A/B
- Même audience, même texte, visuels différents
- Budget : 5-10 EUR/jour pendant 5-7 jours
- Identifier le gagnant (meilleur CTR + coût/conversion)

## Budget recommandé

| Poste | Coût estime |
|-------|-------------|
| Génération visuels (Gemini Flash) | Gratuit |
| Génération visuels (Gemini Pro) | Variable |
| Test A/B Meta Ads (5 jours) | 25-50 EUR |
| **Total production + test** | **~25-50 EUR** |

## Timeline

| Étape | Durée |
|-------|-------|
| `/brief` | 15 min (une fois) |
| `/ad-copy` | 20 min |
| `/visuel-batch` | 30 min (génération + revue) |
| `/gallery` | 15 min |
| `/meta-creative-test` déploiement | 15 min |
| Test A/B (attente) | 5-7 jours |
| Analyse résultats | 15 min |

## Conseils de production

### Mix de styles recommandé
- 3 visuels Gemini Flash (gratuit, rapide, polyvalent)
- 2 visuels Gemini Pro (qualite max, compositions complexes)

### Angles créatifs à tester
1. **Bénéfice** : montrer le résultat obtenu
2. **Problème** : illustrer la douleur du client
3. **Social proof** : témoignage visuel, chiffres
4. **Lifestyle** : le client dans son quotidien améliore
5. **Produit** : focus sur le produit/service en action

### Erreurs courantes
1. **Tous les memes visuels** -> varier les angles, pas juste les couleurs
2. **Trop de visuels** -> 12-15 max par batch, sinon le tri devient penible
3. **Pas de brief** -> sans brief, les visuels manquent de coherence
4. **Tester trop de variables** -> 1 variable a la fois (visuels OU textes)
5. **Pas assez de budget test** -> minimum 5 EUR/jour par variante
6. **Conclure trop vite** -> attendre 1000 impressions par variante minimum

## Cycle de rafraichissement

| Fréquence | Action |
|-----------|--------|
| Toutes les 2 semaines | Vérifier la fréquence Meta (si > 3, rafraichir) |
| Toutes les 4 semaines | Nouveau batch de visuels |
| Apres chaque test | Sauvegarder les apprentissages (`/memory-save`) |
| Trimestriel | Revoir le brief créatif (`/brief`) |

## Apres la production

- `/meta-campaign` : utiliser les visuels gagnants dans une campagne
- `/google-campaign` : adapter les visuels pour Google Display
- `/meta-perf` : suivre les performances
- `/report` : rapport cross-canal
