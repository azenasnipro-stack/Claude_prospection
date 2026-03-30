---
description: Persister les apprentissages de la session dans le bon fichier mémoire. Analyse ce qui a été appris et le stocke dans la bonne couche (identity, knowledge, operational, synthesis).
---
# Memory Save - Persistance des apprentissages

Analyse la session en cours et persiste les apprentissages dans les bons fichiers mémoire.

## Quand activer

- L'utilisateur tape `/memory-save`
- Fin d'une session de travail importante
- Après une campagne, une prospection, ou une analyse significative

## Workflow

### Étape 1 : Analyser la session

Identifier ce qui a été appris ou modifié pendant la session :

```
Catégories à vérifier :
- Identité : changement de positionnement, nouvelle offre, évolution ICP ?
- Knowledge : nouveau framework, leçon apprise, insight concurrent ?
- Operational : nouvelle campagne, template modifié, config changée ?
- Synthesis : métriques à noter, tendance observée ?
```

### Étape 2 : Proposer les sauvegardes

Afficher à l'utilisateur :

```
"J'ai identifié [N] apprentissages à sauvegarder :

1. [TYPE] [description courte]
   → Fichier : memory/[couche]/[fichier].md

2. [TYPE] [description courte]
   → Fichier : memory/[couche]/[fichier].md

...

Tu veux que je sauvegarde tout ? Ou tu veux modifier quelque chose ?"
```

### Étape 3 : Écrire dans les fichiers

Pour chaque apprentissage validé :

1. Lire le fichier cible avec Read
2. Ajouter le contenu au bon endroit (section existante ou nouvelle)
3. Dater chaque entrée : `> Ajouté le [date]`

### Étape 4 : Mettre à jour brain.md

Mettre à jour `memory/brain.md` :
- Section "Dernière session" avec date et résumé
- Section "Contexte actuel" si le contexte a changé
- Section "Actions suggérées" si de nouvelles actions émergent

### Étape 5 : Confirmer

```
"Sauvegarde terminée !

[N] apprentissages persistés :
- memory/[couche]/[fichier].md : [description]
- ...

brain.md mis à jour.

Ces infos seront disponibles à la prochaine session."
```

## Table de routage mémoire

| Type d'info | Fichier cible |
|-------------|---------------|
| Changement de nom, entreprise, offre | `memory/identity/persona.md` |
| Évolution du client idéal | `memory/identity/persona.md (section Client Idéal)` |
| Changement de marque/style | `memory/identity/brand.md` |
| Nouvelle offre ou pricing | `memory/identity/offer.md` |
| Framework ou méthode découverte | `memory/knowledge/frameworks.md` |
| Erreur à ne pas reproduire | `memory/knowledge/lessons.md` |
| Info sur un concurrent | `memory/knowledge/competitors.md` |
| Tendance ou signal marché | `memory/knowledge/market-insights.md` |
| ID Airtable, config technique | `memory/operational/config.md` |
| Nouveau template de message | `memory/operational/templates.md` |
| Séquence modifiée | `memory/operational/sequences.md` |
| Campagne lancée/terminée | `memory/operational/campaigns-log.md` |
| Config Google/Meta Ads | `memory/operational/ads-config.md` |

## Règles

- TOUJOURS demander confirmation avant d'écrire
- TOUJOURS dater les entrées
- NE PAS dupliquer : si l'info existe déjà, la mettre à jour
- NE PAS sauvegarder des infos éphémères (juste utiles pour cette session)
- TOUJOURS mettre à jour brain.md après les sauvegardes
- Garder les entrées concises et actionnables
