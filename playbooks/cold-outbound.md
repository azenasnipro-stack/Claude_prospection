# Playbook : Cold Outbound

> Pipeline complet d'outbound multi-canal : LinkedIn + Email. Recherche, messages personnalisés, sequence, suivi.

## Vue d'ensemble

```
/research → /prospect → /icebreaker → /cold-email → /sequence → /followup → /report
```

**Durée estimee** : 45-60 minutes pour le setup, puis 15 min/jour
**Fréquence** : Quotidienne (envoi) + Hebdomadaire (analyse)
**Objectif** : Générer des RDV qualifiés via LinkedIn et Email

## Étapes

### 1. Rechercher les cibles (`/research`)
- Identifier les entreprises cibles
- Comprendre leur contexte (posts, actualites)
- Trouver les décision-makers

### 2. Trouver les leads (`/prospect`)
- Rechercher les profils correspondant a l'ICP
- Filtrer, dedupliquer et scorer
- Inserer dans le CRM Airtable

### 3. Créer les messages d'approche (`/icebreaker`)
- Générer des messages personnalisés pour chaque lead
- Contextualiser avec les infos du profil LinkedIn
- Valider un exemple avant la génération en masse

### 4. Envoyer des cold emails (`/cold-email`)
- Envoyer des emails de prospection via Gmail (gws)
- Template personnalisé par lead (50-125 mots max)
- Respecter les limites Gmail (100/jour gratuit, 1500/jour Workspace)
- Mise à jour automatique du CRM apres chaque envoi

### 5. Designer la sequence (`/sequence`)
- Définir le calendrier de relances LinkedIn + Email
- 3-4 touches espacées de 3-5 jours
- Varier les angles et les canaux à chaque relance

### 6. Relancer intelligemment (`/followup`)
- Identifier les leads a relancer
- Varier les angles et les canaux (LinkedIn, Email)
- Logger dans le CRM

### 7. Analyser les résultats (`/report`)
- Taux de réponse LinkedIn + Email
- Conversion en RDV
- Ajustements de l'ICP si nécessaire

## Cadence type

| Jour | Matin | Apres-midi |
|------|-------|------------|
| Lundi | Envoi messages LinkedIn (batch 1) | Cold emails (batch 1) |
| Mardi | Relances J+3 (LinkedIn + Email) | Prospection nouveaux leads |
| Mercredi | Envoi messages LinkedIn (batch 2) | Cold emails (batch 2) |
| Jeudi | Relances J+3 (LinkedIn + Email) | Prospection nouveaux leads |
| Vendredi | Analyse + ajustements | Préparation semaine suivante |
