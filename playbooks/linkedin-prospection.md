# Playbook : Prospection LinkedIn

> Pipeline complet de prospection LinkedIn, de la recherche de leads a l'envoi de messages personnalises.

## Vue d'ensemble

```
/icp → /prospect → /enrich → /score → /icebreaker → /crm
```

**Duree estimee** : 30-45 minutes pour une session complete
**Frequence recommandee** : 2-3 fois par semaine
**Objectif** : 30-50 leads qualifies par session, avec messages prets a envoyer

## Etapes

### 1. Definir/verifier l'ICP (`/icp`)

**Premiere fois uniquement.** Definis ton profil client ideal :
- Titres de poste cibles
- Secteurs
- Localisation
- Taille d'entreprise
- Criteres d'exclusion

**Skip si** : ton ICP est deja defini dans `memory/identity/icp.md`

### 2. Chercher des leads (`/prospect`)

Lance une session de prospection :
- Definis le nombre de leads souhaites (30-50 recommande)
- Le systeme genere des variantes de mots-cles
- 5-6 recherches LinkedIn executees
- Leads filtres, dedupliques et scores
- Insertion dans le CRM apres validation

**Tips :**
- Varie les sessions (un jour les CEO, un jour les CMO)
- Teste des mots-cles en anglais ET en francais
- Surveille le taux de pertinence (si < 50%, affine ton ICP)

### 3. Enrichir les profils (`/enrich`)

Enrichis les leads les plus prometteurs :
- Scrape le profil LinkedIn complet
- Recupere les posts de l'entreprise
- Identifie les signaux d'achat
- Genere des points d'accroche pour l'icebreaker

**Tips :**
- Priorise les leads avec score > 70
- Limite a 10-15 leads par session (rate limiting)
- Note les signaux forts (changement de poste, levee de fonds)

### 4. Scorer les leads (`/score`)

Recalcule les scores avec les donnees enrichies :
- Categorie A (80-100) : contacter en priorite
- Categorie B (60-79) : bon potentiel
- Categorie C (40-59) : a qualifier
- Categorie D (0-39) : ignorer

### 5. Generer les icebreakers (`/icebreaker`)

Genere des messages d'approche personnalises :
- Commence par les leads categorie A
- Valide un exemple avant la generation en masse
- Chaque message est unique et contextualise
- Stocke dans la colonne Icebreaker du CRM

**Tips :**
- Varie les questions entre les leads
- Mentionne TOUJOURS un element specifique du profil
- Teste differents tons et ajuste

### 6. Suivre dans le CRM (`/crm`)

Consulte et gere tes leads :
- Filtre par statut, score, secteur
- Mets a jour les statuts apres envoi des messages
- Planifie les relances avec `/followup`
- Suis tes stats de conversion

## Metriques a suivre

| Metrique | Cible | Comment mesurer |
|----------|-------|-----------------|
| Leads trouves / session | 30-50 | `/prospect` |
| Taux de pertinence | > 60% | Leads score A+B / Total |
| Icebreakers generes | 100% des leads A | `/icebreaker` |
| Taux de reponse | > 20% | `/crm` (Contacte → Interesse) |
| Taux de qualification | > 5% | `/crm` (Interesse → Qualifie) |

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
2. **Messages generiques** : Chaque icebreaker doit mentionner un element specifique
3. **Pas de relance** : 80% des deals se font apres la 2eme ou 3eme relance
4. **Pas de suivi CRM** : Si tu ne mets pas a jour les statuts, tu perds le fil
5. **Sessions trop longues** : 5-6 recherches max par session LinkedIn
