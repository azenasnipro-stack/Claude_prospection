---
name: gtm-roadmap
description: Generer un plan Go-To-Market sur 90 jours base sur l'ICP, les ressources disponibles, et les objectifs de l'utilisateur.
trigger_keywords:
  - gtm roadmap
  - plan gtm
  - roadmap
  - plan 90 jours
  - strategie go to market
  - plan marketing
  - plan action
related_skills:
  - icp
  - positioning
  - prospect
  - content-plan
---

# GTM Roadmap - Plan 90 Jours

Genere un plan Go-To-Market actionnable sur 90 jours.

## Quand activer

- L'utilisateur tape `/gtm-roadmap`
- L'utilisateur demande un plan marketing ou un plan d'action

## Pre-requis

```
1. Lire memory/identity/persona.md -> profil utilisateur
2. Lire memory/identity/icp.md -> client ideal
3. Lire memory/identity/offer.md -> offre et prix
4. Lire memory/operational/config.md -> MCPs connectes
5. Lire memory/operational/campaigns-log.md -> historique (optionnel)
```

## Workflow

### Etape 1 : Comprendre le contexte

```
"Pour creer ton plan GTM 90 jours, j'ai besoin de quelques infos :

Question 1 : Quel est ton objectif principal pour les 90 prochains jours ?
a) Generer mes premiers clients (je demarre)
b) Augmenter mon nombre de leads qualifies
c) Lancer mes premieres campagnes publicitaires (Google/Meta)
d) Scaler ce qui marche deja
e) Autre (decris)"
```

```
"Question 2 : Quel budget mensuel tu peux allouer au marketing ?
a) 0 EUR (100% organique)
b) < 500 EUR/mois
c) 500-2000 EUR/mois
d) > 2000 EUR/mois"
```

```
"Question 3 : Combien de temps par semaine tu peux consacrer au marketing ?
a) < 2h
b) 2-5h
c) 5-10h
d) > 10h (temps plein)"
```

### Etape 2 : Generer le plan

Selon les reponses, generer un plan structure :

```
PLAN GTM 90 JOURS - [Nom/Entreprise]
Objectif : [objectif]
Budget : [budget]/mois
Temps : [temps]/semaine

=== MOIS 1 : FONDATION (Semaines 1-4) ===

Semaine 1 : Setup
- [ ] Configurer le CRM (/onboarding)
- [ ] Definir l'ICP (/icp)
- [ ] Creer le template icebreaker
- [ ] Premiere session de prospection (/prospect)

Semaine 2 : Premiers contacts
- [ ] 2 sessions de prospection (objectif : 80 leads)
- [ ] Enrichir les top 30 leads (/enrich)
- [ ] Generer les icebreakers (/icebreaker)
- [ ] Envoyer les 30 premiers messages

Semaine 3 : Contenu + Relances
- [ ] Publier 2 posts LinkedIn (/post)
- [ ] Relancer les leads contactes (/followup)
- [ ] Nouvelle session de prospection
- [ ] Analyser les premiers resultats

Semaine 4 : Optimisation
- [ ] Revue du mois (/weekly)
- [ ] Ajuster l'ICP selon les resultats
- [ ] Raffiner le template icebreaker
- [ ] Definir les metriques cles

=== MOIS 2 : ACCELERATION (Semaines 5-8) ===

[Si budget > 0 :]
Semaine 5 : Lancement Ads
- [ ] Creer le brief creatif (/brief)
- [ ] Generer les premiers visuels (/visuel)
- [ ] Configurer Google Ads (/google-ads-setup)
- [ ] Lancer une premiere campagne test (/google-campaign)

[Continuer selon contexte...]

=== MOIS 3 : SCALE (Semaines 9-12) ===

[Adapter selon les resultats du mois 2...]

=== METRIQUES CLES ===

| Metrique | Mois 1 | Mois 2 | Mois 3 |
|----------|--------|--------|--------|
| Leads generes | 150 | 300 | 500 |
| Leads contactes | 80 | 200 | 350 |
| Taux de reponse | 15% | 20% | 25% |
| RDV obtenus | 5 | 15 | 30 |
| Clients signes | 1-2 | 3-5 | 5-10 |
[Adapter selon offre et prix]

=== RITUEL HEBDOMADAIRE ===

Chaque vendredi :
1. /weekly : revue de la semaine
2. /dashboard : check des metriques
3. /memory-save : sauvegarder les lecons
```

### Etape 3 : Valider et sauvegarder

```
"Voici ton plan GTM 90 jours. Tu veux :
a) Valider tel quel
b) Ajuster les objectifs
c) Ajouter/retirer des actions
d) Changer le rythme"
```

Sauvegarder dans `memory/knowledge/frameworks.md` section "Plan GTM Actif".

### Etape 4 : Prochaines etapes

```
"Plan sauvegarde ! Pour commencer :

Cette semaine, tes 3 priorites :
1. [Action 1] -> /[commande]
2. [Action 2] -> /[commande]
3. [Action 3] -> /[commande]

Lance la premiere quand tu es pret !"
```

## Regles

- TOUJOURS adapter le plan au budget et au temps disponible
- TOUJOURS commencer par l'organique avant les ads
- TOUJOURS inclure des metriques mesurables
- NE PAS surcharger (max 4-5 actions par semaine pour < 5h/semaine)
- TOUJOURS inclure le rituel hebdomadaire (/weekly)
- Les objectifs doivent etre REALISTES (pas 1000 leads la premiere semaine)
