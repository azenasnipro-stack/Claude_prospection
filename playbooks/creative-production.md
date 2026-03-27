# Playbook : Creative Production

> Du brief creatif a des visuels publicitaires testes et optimises.

## Vue d'ensemble

```
/brief → /ad-copy → /visuel-batch → /gallery → /meta-creative-test
```

**Duree** : 2-3h pour une production complete
**Frequence** : Toutes les 2-4 semaines (rafraichir les creatives)
**Objectif** : Produire des visuels performants pour les campagnes pub

## Pre-requis

- ICP defini (`memory/identity/icp.md`)
- fal.ai configure (`FAL_API_KEY`)
- Airtable configure (`memory/operational/config.md`)
- Meta Ads connecte (si tu veux tester les creatives en live)

## Etapes

### 1. Definir l'identite visuelle (`/brief`)
- Couleurs de marque, style graphique, ton
- Elements recurrents et elements a eviter
- Sauvegarde dans `brand.md` pour enrichissement automatique des prompts

### 2. Ecrire les textes publicitaires (`/ad-copy`)
- Canal : Meta Ads (ou Google Ads)
- 3-5 variantes de texte
- Primary text, headline, description
- Angles : benefice, probleme-solution, social proof, urgence, story

### 3. Generer les visuels (`/visuel-batch`)
- Definir le prompt de base (lie a l'offre et l'ICP)
- Matrice : 2 modeles x 2 formats x 3 variations = 12 visuels
- Budget type : ~$0.60-$1.50 selon les modeles choisis
- Enrichissement automatique avec le brief creatif

### 4. Trier et valider (`/gallery`)
- Passer en revue chaque visuel
- Valider les meilleurs, rejeter les moins bons
- Exporter les visuels valides
- Taux de validation cible : 40-60%

### 5. Tester en conditions reelles (`/meta-creative-test`)
- Deployer 3-5 visuels valides dans un test A/B
- Meme audience, meme texte, visuels differents
- Budget : 5-10 EUR/jour pendant 5-7 jours
- Identifier le gagnant (meilleur CTR + cout/conversion)

## Budget recommande

| Poste | Cout estime |
|-------|-------------|
| Generation visuels (12 images) | $0.50-$1.80 |
| Generation visuels (20 images) | $0.80-$3.00 |
| Test A/B Meta Ads (5 jours) | 25-50 EUR |
| **Total production + test** | **~30-55 EUR** |

## Timeline

| Etape | Duree |
|-------|-------|
| `/brief` | 15 min (une fois) |
| `/ad-copy` | 20 min |
| `/visuel-batch` | 30 min (generation + revue) |
| `/gallery` | 15 min |
| `/meta-creative-test` deploiement | 15 min |
| Test A/B (attente) | 5-7 jours |
| Analyse resultats | 15 min |

## Conseils de production

### Mix de styles recommande
- 2 visuels photorealistes (Flux 2 Pro)
- 1 visuel design/graphique (Recraft V4)
- 1 visuel avec texte si besoin (Ideogram V3)
- 1 visuel haute qualite pour la hero image (Nano Banana Pro)

### Angles creatifs a tester
1. **Benefice** : montrer le resultat obtenu
2. **Probleme** : illustrer la douleur du client
3. **Social proof** : temoignage visuel, chiffres
4. **Lifestyle** : le client dans son quotidien ameliore
5. **Produit** : focus sur le produit/service en action

### Erreurs courantes
1. **Tous les memes visuels** -> varier les angles, pas juste les couleurs
2. **Trop de visuels** -> 12-15 max par batch, sinon le tri devient penible
3. **Pas de brief** -> sans brief, les visuels manquent de coherence
4. **Tester trop de variables** -> 1 variable a la fois (visuels OU textes)
5. **Pas assez de budget test** -> minimum 5 EUR/jour par variante
6. **Conclure trop vite** -> attendre 1000 impressions par variante minimum

## Cycle de rafraichissement

| Frequence | Action |
|-----------|--------|
| Toutes les 2 semaines | Verifier la frequence Meta (si > 3, rafraichir) |
| Toutes les 4 semaines | Nouveau batch de visuels |
| Apres chaque test | Sauvegarder les apprentissages (`/memory-save`) |
| Trimestriel | Revoir le brief creatif (`/brief`) |

## Apres la production

- `/meta-campaign` : utiliser les visuels gagnants dans une campagne
- `/google-campaign` : adapter les visuels pour Google Display
- `/meta-perf` : suivre les performances
- `/report` : rapport cross-canal
