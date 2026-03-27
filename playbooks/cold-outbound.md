# Playbook : Cold Outbound

> Pipeline complet d'outbound multicanal : recherche, email, sequence, suivi.

## Vue d'ensemble

```
/research → /cold-email → /sequence → /followup → /report
```

**Duree estimee** : 45-60 minutes pour le setup, puis 15 min/jour
**Frequence** : Quotidienne (envoi) + Hebdomadaire (analyse)
**Objectif** : Generer des RDV qualifies via email + LinkedIn

## Etapes

### 1. Rechercher les cibles (`/research`)
- Identifier les entreprises cibles
- Comprendre leur contexte (posts, actualites)
- Trouver les decision-makers

### 2. Creer les emails (`/cold-email`)
- Rediger des emails personnalises
- A/B tester les sujets
- Envoyer via Resend (max 50/jour)

### 3. Designer la sequence (`/sequence`)
- Definir le calendrier de relances
- Alterner LinkedIn + Email
- 3-4 touches espacees de 3-5 jours

### 4. Relancer intelligemment (`/followup`)
- Identifier les leads a relancer
- Varier les angles
- Logger dans le CRM

### 5. Analyser les resultats (`/report`)
- Taux d'ouverture des emails
- Taux de reponse
- Conversion en RDV

## Cadence type

| Jour | Matin | Apres-midi |
|------|-------|------------|
| Lundi | Envoi emails (batch 1) | Relances LinkedIn |
| Mardi | Relances emails J+3 | Prospection nouveaux leads |
| Mercredi | Envoi emails (batch 2) | Suivi reponses |
| Jeudi | Relances emails J+3 | Prospection nouveaux leads |
| Vendredi | Analyse + ajustements | Preparation semaine suivante |
