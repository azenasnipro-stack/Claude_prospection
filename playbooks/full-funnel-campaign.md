# Playbook : Full Funnel Campaign

Pipeline complet pour lancer une campagne multi-canal de A a Z.

## Pipeline

```
/positioning → /content-plan → /google-campaign → /meta-campaign → /sequence → /followup → /report
```

## Etapes

### 1. Positionnement (`/positioning`)
**Objectif :** Clarifier ta proposition de valeur avant de depenser en pub.

- Definir le statement de positionnement
- Hierarchie de messaging (titre, sous-titre, preuves)
- Differenciateurs vs concurrents

**Output :** Message cle, angles de communication, ton

### 2. Plan de contenu (`/content-plan`)
**Objectif :** Planifier le contenu organique qui soutient la campagne payante.

- Calendrier editorial aligne avec la campagne
- Posts LinkedIn de teasing avant le lancement
- Contenu de preuve sociale pendant la campagne

**Output :** Calendrier 2-4 semaines, briefs de contenu

### 3. Campagne Google Ads (`/google-campaign`)
**Objectif :** Capter la demande existante (intent-based).

- Recherche de mots-cles avec `/google-keywords`
- Textes d'annonces alignes avec le positionnement
- Budget recommande : 20-50 EUR/jour pour commencer
- Type : Search (priorite) + Performance Max (optionnel)

**Output :** Campagne Google active, mots-cles, annonces

### 4. Campagne Meta Ads (`/meta-campaign`)
**Objectif :** Creer de la demande (awareness + consideration).

- Audiences basees sur ICP avec `/meta-targeting`
- Visuels generes avec `/visuel-batch` + valides avec `/gallery`
- Budget recommande : 15-40 EUR/jour pour commencer
- Objectif : LEADS ou TRAFFIC selon le funnel

**Output :** Campagne Meta active, audiences, creatives

### 5. Sequence de nurturing (`/sequence`)
**Objectif :** Nurturir les leads entrants via LinkedIn.

- Sequence de messages pour les leads "Interesse"
- Messages de preuve sociale et cas clients
- Message d'offre avec CTA clair

**Output :** Sequence LinkedIn configuree

### 6. Relances (`/followup`)
**Objectif :** Convertir les leads qualifies.

- Identifier les leads chauds sans reponse
- Relances contextualisees
- Mise a jour du CRM

**Output :** Leads relances, CRM a jour

### 7. Rapport (`/report`)
**Objectif :** Mesurer l'impact global de la campagne.

- Rapport cross-canal : Google + Meta + LinkedIn + CRM
- ROI global de la campagne
- Recommandations d'optimisation

**Output :** Rapport complet, insights sauves dans lessons.md

---

## Budget estimatif

| Poste | Budget/semaine | Notes |
|-------|---------------|-------|
| Google Ads | 140-350 EUR | 20-50 EUR/jour |
| Meta Ads | 105-280 EUR | 15-40 EUR/jour |
| Visuels OpenRouter | 0 EUR (Gemini Flash gratuit) | Generation initiale |
| **Total semaine 1** | **~250-640 EUR** | Hors creation de contenu |

## Timeline recommandee

| Jour | Action |
|------|--------|
| J0 | `/positioning` + `/content-plan` |
| J1 | `/google-campaign` + `/meta-campaign` (creation) |
| J2 | `/visuel-batch` + `/gallery` (visuels Meta) |
| J3 | `/sequence` (nurturing LinkedIn) |
| J4 | Lancement des campagnes |
| J7 | Premier `/report` |
| J14 | `/report` + optimisations |
| J30 | Bilan complet + decision scale/pivot |

## Metriques cles a surveiller

| Metrique | Seuil acceptable | Action si en-dessous |
|----------|-----------------|---------------------|
| CTR Google | > 3% | Revoir les annonces |
| CTR Meta | > 1% | Revoir les visuels |
| CPC Google | < 2 EUR | Ajuster les encheres |
| CPM Meta | < 15 EUR | Elargir l'audience |
| Taux de conversion landing | > 2% | Optimiser la page |
| ROAS global | > 2x | Revoir le ciblage |
| Cout par lead | < 30 EUR | Optimiser le funnel |

## Conseils

- **Semaine 1 :** Ne pas toucher aux campagnes, laisser les algorithmes apprendre
- **Semaine 2 :** Premiers ajustements basees sur les donnees
- **Ne JAMAIS lancer Google et Meta avec le meme budget** : commencer par celui qui a le plus de sens pour ton offre (intent = Google, awareness = Meta)
- **Contenu organique en parallele** : les posts LinkedIn gratuits soutiennent les campagnes payantes
- **Mesurer le ROAS global** (pas par canal) : un clic Google peut convertir via LinkedIn

## Prochaines etapes apres le playbook

- `/google-optimize` : optimiser les campagnes Google
- `/meta-creative-test` : A/B tester les visuels Meta
- `/weekly` : rituel hebdomadaire de suivi
