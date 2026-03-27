---
name: audit
description: Analyse approfondie d'un concurrent via LinkedIn - profil, contenu, positionnement, audience, forces et faiblesses.
trigger_keywords:
  - audit
  - concurrent
  - concurrence
  - analyser concurrent
  - benchmark
  - veille
  - competitor
related_skills:
  - positioning
  - icp
  - market-scan
  - content-plan
---

# Audit Concurrent

Analyse approfondie d'un concurrent via LinkedIn.

## Quand activer

- L'utilisateur tape `/audit`
- L'utilisateur demande d'analyser un concurrent

## Workflow

### Etape 1 : Identifier le concurrent

```
"Quel concurrent tu veux analyser ?

Donne-moi :
a) Son nom ou le nom de son entreprise
b) Son URL LinkedIn (si tu l'as)
c) Son site web (optionnel)"
```

### Etape 2 : Scraper les donnees

```
1. Profil personnel :
   mcp__linkedin__get_person_profile(url=linkedin_url)
   ou
   mcp__linkedin__search_people(keywords="nom entreprise")

2. Profil entreprise :
   mcp__linkedin__get_company_profile(company_name=entreprise)

3. Posts recents :
   mcp__linkedin__get_company_posts(company_name=entreprise)
```

### Etape 3 : Analyser et structurer

```
"=== AUDIT CONCURRENT : [Nom] ===

PROFIL :
- Nom : [nom complet]
- Titre : [headline LinkedIn]
- Entreprise : [nom] ([taille], [secteur])
- Localisation : [ville/pays]

POSITIONNEMENT :
- Proposition de valeur : [deduite du profil/bio]
- Cible apparente : [qui ils ciblent]
- Ton/style : [professionnel, decontracte, technique...]

OFFRE (si visible) :
- Produit/service principal : [description]
- Pricing : [si visible]
- CTA principal : [ce qu'ils proposent]

CONTENU LINKEDIN :
- Frequence : ~[X] posts/semaine
- Types : [posts texte, carrousels, videos, articles...]
- Themes recurrents : [liste des themes]
- Engagement moyen : [likes, commentaires]
- Post le plus performant : [description + metriques]

FORCES :
1. [Force 1]
2. [Force 2]
3. [Force 3]

FAIBLESSES / OPPORTUNITES :
1. [Ce qu'ils ne font pas bien ou pas du tout]
2. [Angle non couvert]
3. [Segment non adresse]

ENSEIGNEMENTS POUR TOI :
1. [Ce que tu peux apprendre/copier]
2. [Comment te differencier]
3. [Opportunite a saisir]"
```

### Etape 4 : Sauvegarder

Ecrire dans `memory/knowledge/competitors.md` :

```markdown
## [Nom du concurrent] - Audit du [date]

**Positionnement :** [resume]
**Cible :** [resume]
**Forces :** [liste]
**Faiblesses :** [liste]
**Differenciation vs nous :** [comment se differencier]
```

### Etape 5 : Actions suggerees

```
"Audit sauvegarde !

Basee sur cette analyse, je te recommande :
1. [Action concrete 1] -> /[commande]
2. [Action concrete 2] -> /[commande]
3. [Action concrete 3] -> /[commande]

Tu veux analyser un autre concurrent ou passer a l'action ?"
```

## Regles

- TOUJOURS rester factuel (pas de jugement subjectif)
- TOUJOURS inclure des enseignements actionnables
- NE PAS copier le concurrent - s'en inspirer pour se DIFFERENCIER
- TOUJOURS sauvegarder l'analyse dans competitors.md
- Si le profil est introuvable, informer l'utilisateur clairement
- Limiter a 1-2 audits par session (consomme des recherches LinkedIn)
