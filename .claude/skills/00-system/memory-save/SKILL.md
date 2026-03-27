---
name: memory-save
description: Persister les apprentissages de la session dans le bon fichier memoire. Analyse ce qui a ete appris et le stocke dans la bonne couche (identity, knowledge, operational, synthesis).
trigger_keywords:
  - memory-save
  - sauvegarder
  - memoriser
  - retenir
  - persister
  - save
related_skills:
  - brain-status
  - weekly
---

# Memory Save - Persistence des apprentissages

Analyse la session en cours et persiste les apprentissages dans les bons fichiers memoire.

## Quand activer

- L'utilisateur tape `/memory-save`
- Fin d'une session de travail importante
- Apres une campagne, une prospection, ou une analyse significative

## Workflow

### Etape 1 : Analyser la session

Identifier ce qui a ete appris ou modifie pendant la session :

```
Categories a verifier :
- Identite : changement de positionnement, nouvelle offre, evolution ICP ?
- Knowledge : nouveau framework, lecon apprise, insight concurrent ?
- Operational : nouvelle campagne, template modifie, config changee ?
- Synthesis : metriques a noter, tendance observee ?
```

### Etape 2 : Proposer les sauvegardes

Afficher a l'utilisateur :

```
"J'ai identifie [N] apprentissages a sauvegarder :

1. [TYPE] [description courte]
   → Fichier : memory/[couche]/[fichier].md

2. [TYPE] [description courte]
   → Fichier : memory/[couche]/[fichier].md

...

Tu veux que je sauvegarde tout ? Ou tu veux modifier quelque chose ?"
```

### Etape 3 : Ecrire dans les fichiers

Pour chaque apprentissage valide :

1. Lire le fichier cible avec Read
2. Ajouter le contenu au bon endroit (section existante ou nouvelle)
3. Dater chaque entree : `> Ajoute le [date]`

### Etape 4 : Mettre a jour brain.md

Mettre a jour `memory/brain.md` :
- Section "Derniere session" avec date et resume
- Section "Contexte actuel" si le contexte a change
- Section "Actions suggerees" si de nouvelles actions emergent

### Etape 5 : Confirmer

```
"Sauvegarde terminee !

[N] apprentissages persistes :
- memory/[couche]/[fichier].md : [description]
- ...

brain.md mis a jour.

Ces infos seront disponibles a la prochaine session."
```

## Table de routage memoire

| Type d'info | Fichier cible |
|-------------|---------------|
| Changement de nom, entreprise, offre | `memory/identity/persona.md` |
| Evolution du client ideal | `memory/identity/icp.md` |
| Changement de marque/style | `memory/identity/brand.md` |
| Nouvelle offre ou pricing | `memory/identity/offer.md` |
| Framework ou methode decouverte | `memory/knowledge/frameworks.md` |
| Erreur a ne pas reproduire | `memory/knowledge/lessons.md` |
| Info sur un concurrent | `memory/knowledge/competitors.md` |
| Tendance ou signal marche | `memory/knowledge/market-insights.md` |
| ID Airtable, config technique | `memory/operational/config.md` |
| Nouveau template de message | `memory/operational/templates.md` |
| Sequence modifiee | `memory/operational/sequences.md` |
| Campagne lancee/terminee | `memory/operational/campaigns-log.md` |
| Config Google/Meta Ads | `memory/operational/ads-config.md` |

## Regles

- TOUJOURS demander confirmation avant d'ecrire
- TOUJOURS dater les entrees
- NE PAS dupliquer : si l'info existe deja, la mettre a jour
- NE PAS sauvegarder des infos ephemeres (juste utiles pour cette session)
- TOUJOURS mettre a jour brain.md apres les sauvegardes
- Garder les entrees concises et actionnables
