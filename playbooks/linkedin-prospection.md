# Playbook : Prospection LinkedIn

> Pipeline complet de prospection LinkedIn, de la recherche de leads a l'envoi de messages personnalisés.

## Vue d'ensemble

```
/icp → /prospect → /enrich → /score → /icebreaker → /crm
```

**Durée estimee** : 30-45 minutes pour une session complete
**Fréquence recommandee** : 2-3 fois par semaine
**Objectif** : 30-50 leads qualifiés par session, avec messages prêts à envoyer

## Étapes

### 1. Définir/vérifier l'ICP (`/icp`)

**Première fois uniquement.** Definis ton profil client ideal :
- Titres de poste cibles
- Secteurs
- Localisation
- Taille d'entreprise
- Critères d'exclusion

**Skip si** : ton ICP est déjà défini dans `memory/identity/persona.md (section Client Ideal)`

### 2. Chercher des leads (`/prospect`)

Lance une session de prospection :
- Definis le nombre de leads souhaites (30-50 recommandé)
- Le système généré des variantes de mots-clés
- 5-6 recherches LinkedIn executees
- Leads filtres, dedupliques et scores
- Insertion dans le CRM apres validation

**Tips :**
- Varie les sessions (un jour les CEO, un jour les CMO)
- Teste des mots-clés en anglais ET en francais
- Surveille le taux de pertinence (si < 50%, affine ton ICP)

### 3. Enrichir les profils (`/enrich`)

Enrichis les leads les plus prometteurs :
- Scrape le profil LinkedIn complet
- Recupere les posts de l'entreprise
- Identifie les signaux d'achat
- Généré des points d'accroche pour l'icebreaker

**Tips :**
- Priorise les leads avec score > 70
- Limite a 10-15 leads par session (rate limiting)
- Note les signaux forts (changement de poste, levée de fonds)

### 4. Scorer les leads (`/score`)

Recalcule les scores avec les donnees enrichies :
- Categorie A (80-100) : contacter en priorité
- Categorie B (60-79) : bon potentiel
- Categorie C (40-59) : a qualifier
- Categorie D (0-39) : ignorer

### 5. Générer les icebreakers (`/icebreaker`)

Généré des messages d'approche personnalisés :
- Commence par les leads categorie A
- Valide un exemple avant la génération en masse
- Chaque message est unique et contextualise
- Stocke dans la colonne Icebreaker du CRM

**Tips :**
- Varie les questions entre les leads
- Mentionne TOUJOURS un element spécifique du profil
- Teste différents tons et ajuste

### 6. Suivre dans le CRM (`/crm`)

Consulte et gere tes leads :
- Filtre par statut, score, secteur
- Mets à jour les statuts apres envoi des messages
- Planifié les relances avec `/followup`
- Suis tes stats de conversion

## Métriques a suivre

| Métrique | Cible | Comment mesurer |
|----------|-------|-----------------|
| Leads trouves / session | 30-50 | `/prospect` |
| Taux de pertinence | > 60% | Leads score A+B / Total |
| Icebreakers générés | 100% des leads A | `/icebreaker` |
| Taux de réponse | > 20% | `/crm` (Contacté → Intéressé) |
| Taux de qualification | > 5% | `/crm` (Intéressé → Qualifié) |

## Cadence recommandee

| Jour | Action | Commande |
|------|--------|----------|
| Lundi | Prospection + enrichissement | `/prospect` → `/enrich` |
| Mardi | Scoring + icebreakers | `/score` → `/icebreaker` |
| Mercredi | Envoi des messages + relances | `/followup` |
| Jeudi | Prospection + enrichissement | `/prospect` → `/enrich` |
| Vendredi | Revue hebdo + ajustements | `/weekly` → `/crm` |

## Erreurs courantes

1. **Trop de leads, pas assez de qualite** : Mieux vaut 20 leads score A que 100 leads score C
2. **Messages génériques** : Chaque icebreaker doit mentionner un element spécifique
3. **Pas de relance** : 80% des deals se font apres la 2eme ou 3eme relance
4. **Pas de suivi CRM** : Si tu ne mets pas à jour les statuts, tu perds le fil
5. **Sessions trop longues** : 5-6 recherches max par session LinkedIn
