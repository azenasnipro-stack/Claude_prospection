---
description: Scorer et prioriser les leads du CRM selon leur fit avec l'ICP. Recalculé les scores avec les données enrichies et classe par priorité.
---
# Scoring et Priorisation des Leads

Calcule un score ICP pour chaque lead et les classe par priorité.

## Quand activer

- L'utilisateur tape `/score`
- Après un enrichissement pour recalculér les scores
- L'utilisateur demande de prioriser ses leads

## Prérequis

```
1. Lire memory/identity/persona.md (section Client Idéal) -> critères du client idéal
2. Lire memory/operational/config.md -> IDs Airtable
3. Vérifier qu'il y a des leads dans le CRM
```

## Workflow

### Étape 1 : Sélectionner les leads a scorer

```
"Quels leads tu veux scorer ?

a) Tous les leads (recommandé si c'est la première fois)
b) Les leads sans score
c) Les leads récemment enrichis
d) Un segment spécifique (donne-moi le filtre)"
```

### Étape 2 : Récupérer les leads et l'ICP

```
1. Lire memory/identity/persona.md (section Client Idéal) :
   - Titres cibles (poids fort)
   - Secteurs cibles
   - Localisation ciblée
   - Taille d'entreprise ciblée
   - Description du client idéal
   - Critères d'exclusion

2. Récupérer les leads depuis Airtable :
   mcp__airtable__list_records(baseId, tableId, maxRecords=100)
```

### Étape 3 : Calculer le score ICP (0-100)

Pour chaque lead :

```
GRILLE DE SCORING :

1. Titre de poste (40 points max) :
   - Correspond exactement a un titre ICP : 40
   - Contient un mot-clé du titre ICP : 25
   - Titre senior/décision-maker mais différent : 15
   - Aucune correspondance : 0

2. Secteur (20 points max) :
   - Correspond exactement a un secteur ICP : 20
   - Secteur adjacent/compatible : 10
   - Inconnu : 5
   - Exclu explicitement : -20 (score minimum 0)

3. Localisation (15 points max) :
   - Zone exacte de l'ICP : 15
   - Même pays mais autre zone : 8
   - Autre pays mais francophone : 5
   - Hors zone : 0

4. Taille d'entreprise (15 points max) :
   - Correspond a la tranche ICP : 15
   - Tranche adjacente : 8
   - Inconnue : 5
   - Hors cible : 0

5. Signaux d'achat (10 points max) :
   - Changement de poste récent : +5
   - Entreprise en croissance/recrutement : +3
   - Post LinkedIn récent sur un sujet lié : +3
   - Levée de fonds récente : +5
   - Aucun signal : 0
```

### Étape 4 : Classer par priorité

```
Catégorie A (80-100) : Lead chaud - contacter en priorité
Catégorie B (60-79) : Lead tiède - bon potentiel
Catégorie C (40-59) : Lead froid - à qualifier
Catégorie D (0-39) : Hors cible - à ignorer ou retirer
```

### Étape 5 : Afficher les résultats

```
"Scoring terminé pour [X] leads !

CATEGORIE A - Priorité haute ([N] leads) :
| Nom | Titre | Entreprise | Score | Raison principale |
|-----|-------|-----------|-------|--------------------|
| ... | CEO   | ...       | 92    | Titre + secteur parfait |
| ... | ...   | ...       | 85    | Signaux d'achat forts |

CATEGORIE B - Bon potentiel ([N] leads) :
| Nom | Titre | Entreprise | Score | Raison principale |
|-----|-------|-----------|-------|--------------------|
| ... | ...   | ...       | 72    | Titre OK, secteur adjacent |

CATEGORIE C - A qualifier ([N] leads) :
[Résumé]

CATEGORIE D - Hors cible ([N] leads) :
[Résumé]

Score moyen : [X]/100
Tu veux mettre a jour les scores dans le CRM ?"
```

### Étape 6 : Mettre a jour le CRM

```
Pour chaque lead :
  mcp__airtable__update_records(
    baseId, tableId,
    records: [{
      id: record_id,
      fields: {
        "Score ICP": score_calculé
      }
    }]
  )
```

Batch de 10 records max par appel.

### Étape 7 : Proposer la suite

```
"Scores mis a jour !

Recommandation : commence par les [N] leads de catégorie A.

Prochaines étapes :
- /icebreaker : générer des messages pour les leads catégorie A
- /enrich : enrichir les leads catégorie C pour affiner leur score
- /crm : voir tes leads triés par score"
```

## Règles

- TOUJOURS baser le scoring sur l'ICP défini dans icp.md
- TOUJOURS expliquer pourquoi un lead a un score élevé ou faible
- NE PAS scorer les leads déjà marqués "Client" ou "Perdu"
- TOUJOURS demander validation avant de mettre a jour le CRM
- Le score est un GUIDE, pas une vérité absolue - le préciser a l'utilisateur
