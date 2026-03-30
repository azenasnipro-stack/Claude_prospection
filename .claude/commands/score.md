---
description: Scorer et prioriser les leads du CRM selon leur fit avec l'ICP. Recalcule les scores avec les donnees enrichies et classe par priorité.
---
# Scoring et Priorisation des Leads

Calcule un score ICP pour chaque lead et les classe par priorité.

## Quand activer

- L'utilisateur tape `/score`
- Apres un enrichissement pour recalculer les scores
- L'utilisateur demande de prioriser ses leads

## Prérequis

```
1. Lire memory/identity/persona.md (section Client Ideal) -> critères du client ideal
2. Lire memory/operational/config.md -> IDs Airtable
3. Vérifier qu'il y a des leads dans le CRM
```

## Workflow

### Étape 1 : Selectionner les leads a scorer

```
"Quels leads tu veux scorer ?

a) Tous les leads (recommandé si c'est la première fois)
b) Les leads sans score
c) Les leads recemment enrichis
d) Un segment spécifique (donne-moi le filtre)"
```

### Étape 2 : Récupérer les leads et l'ICP

```
1. Lire memory/identity/persona.md (section Client Ideal) :
   - Titres cibles (poids fort)
   - Secteurs cibles
   - Localisation ciblee
   - Taille d'entreprise ciblee
   - Description du client ideal
   - Criteres d'exclusion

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
   - Changement de poste recent : +5
   - Entreprise en croissance/recrutement : +3
   - Post LinkedIn recent sur un sujet lie : +3
   - Levee de fonds recente : +5
   - Aucun signal : 0
```

### Étape 4 : Classer par priorité

```
Categorie A (80-100) : Lead chaud - contacter en priorité
Categorie B (60-79) : Lead tiede - bon potentiel
Categorie C (40-59) : Lead froid - a qualifier
Categorie D (0-39) : Hors cible - a ignorer ou retirer
```

### Étape 5 : Afficher les résultats

```
"Scoring terminé pour [X] leads !

CATEGORIE A - Priorite haute ([N] leads) :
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
        "Score ICP": score_calcule
      }
    }]
  )
```

Batch de 10 records max par appel.

### Étape 7 : Proposer la suite

```
"Scores mis a jour !

Recommandation : commence par les [N] leads de categorie A.

Prochaines étapes :
- /icebreaker : générer des messages pour les leads categorie A
- /enrich : enrichir les leads categorie C pour affiner leur score
- /crm : voir tes leads tries par score"
```

## Règles

- TOUJOURS baser le scoring sur l'ICP défini dans icp.md
- TOUJOURS expliquer pourquoi un lead a un score eleve ou faible
- NE PAS scorer les leads déjà marques "Client" ou "Perdu"
- TOUJOURS demander validation avant de mettre a jour le CRM
- Le score est un GUIDE, pas une verite absolue - le preciser a l'utilisateur
