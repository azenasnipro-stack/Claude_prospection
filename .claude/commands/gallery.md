---
description: Voir, filtrer, valider ou rejeter les visuels générés. Actions en masse et export.
---
# Visuel Gallery - Gestion des visuels générés

Voir, filtrer, valider/rejeter et exporter les visuels générés.

## Quand activer

- L'utilisateur tape `/gallery`
- L'utilisateur veut voir ou gerer ses visuels

## Prérequis

```
1. Lire memory/operational/config.md -> Base ID Airtable, Table Visuels ID
   Si vide -> "Lance /onboarding d'abord pour configurer Airtable."

2. Vérifier qu'il y a des visuels dans Airtable :
   mcp__airtable__list_records(baseId, tableId, maxRecords=1)
   Si vide -> "Aucun visuel trouve. Lance /visuel ou /visuel-batch pour en générer."
```

## Workflow

### Étape 1 : Filtres

```
"Bienvenue dans ta galerie de visuels !

Comment tu veux filtrer ?
a) Tous les visuels
b) Par campagne
c) Par statut (Généré / Valide / Rejete / Exporte)
d) Par modèle (flux-2-pro / recraft-v4 / ideogram-v3 / nano-banana-pro / nano-banana-2)
e) Par format (square / landscape / story)
f) Les plus récents (10 derniers)"
```

### Étape 2 : Affichage en tableau

```
Récupérer les visuels filtres :
mcp__airtable__search_records(baseId, tableId, filterByFormula, sort)

"=== GALERIE VISUELS ===
Filtre : [filtre applique] | [X] visuels trouves

| # | Nom | Campagne | Modèle | Format | Statut | Date |
|---|-----|----------|--------|--------|--------|------|
| 1 | [nom] | [camp] | [mod] | [fmt] | [stat] | [date] |
| 2 | [nom] | [camp] | [mod] | [fmt] | [stat] | [date] |
| ... |

Que veux-tu faire ?
a) Voir un visuel en detail (donne le numéro)
b) Valider des visuels (ex: 1,3,5)
c) Rejeter des visuels (ex: 2,4)
d) Exporter les visuels valides
e) Changer le filtre
f) Actions en masse"
```

### Étape 3 : Vue detail

Quand l'utilisateur choisit un visuel :

```
"=== VISUEL #[N] ===

[Afficher l'image via Read du fichier local]

Nom : [nom]
Campagne : [campagne]
Modèle : [modèle]
Format : [format] ([dimensions])
Statut : [statut]
Coût : $[coût]
Date : [date]

Prompt utilise :
---
[prompt complet]
---

Actions :
a) Valider ce visuel
b) Rejeter ce visuel
c) Regenerer (même prompt, nouveau résultat)
d) Modifier le prompt et régénérer
e) Retour a la galerie"
```

### Étape 4 : Validation / Rejet

**Validation :**
```
mcp__airtable__update_records(baseId, tableId, [
  { id: recordId, fields: { "Statut": "Valide" } }
])

"Visuel [nom] valide !"
```

**Rejet :**
```
mcp__airtable__update_records(baseId, tableId, [
  { id: recordId, fields: { "Statut": "Rejete" } }
])

"Visuel [nom] rejete."
```

**En masse :**
```
"Tu veux valider les visuels 1, 3, 5 ?

Visuels a valider :
- #1 : [nom] ([modèle], [format])
- #3 : [nom] ([modèle], [format])
- #5 : [nom] ([modèle], [format])

Confirme ? (oui / non)"

Si oui :
mcp__airtable__update_records(baseId, tableId, [
  { id: id1, fields: { "Statut": "Valide" } },
  { id: id3, fields: { "Statut": "Valide" } },
  { id: id5, fields: { "Statut": "Valide" } }
])

"3 visuels valides !"
```

### Étape 5 : Export

```
"Exporter les visuels valides :

Visuels a exporter :
| # | Nom | Format | Campagne |
|---|-----|--------|----------|
| 1 | [nom] | [fmt] | [camp] |
| 3 | [nom] | [fmt] | [camp] |
| 5 | [nom] | [fmt] | [camp] |

Dossier d'export : export/[campagne]/

On exporte ? (oui / non)"

Si oui :
1. Créer le dossier export/{campagne}/ si nécessaire
2. Copier chaque visuel valide depuis generated/ vers export/
3. Mettre a jour le statut Airtable : "Exporte"

"[X] visuels exportes dans export/[campagne]/
Prets a utiliser dans tes campagnes !"
```

### Étape 6 : Actions en masse

```
"Actions en masse disponibles :

a) Valider TOUS les visuels d'une campagne
b) Rejeter TOUS les visuels d'un modèle
c) Exporter TOUS les visuels valides
d) Supprimer les fichiers locaux des visuels rejetes
e) Regenerer tous les visuels rejetes (même prompts)"

Note : "Supprimer" ne supprime que les fichiers locaux,
       les enregistrements Airtable sont conserves pour l'historique.
```

### Étape 7 : Statistiques

```
"=== STATS VISUELS ===

| Statut | Nombre | % |
|--------|--------|---|
| Généré | [X] | [X]% |
| Valide | [X] | [X]% |
| Rejete | [X] | [X]% |
| Exporte | [X] | [X]% |

Par modèle :
| Modèle | Total | Valides | Taux validation |
|--------|-------|---------|-----------------|
| flux-2-pro | [X] | [X] | [X]% |
| recraft-v4 | [X] | [X] | [X]% |
| ... |

Coût total dépense : $[X]
Coût par visuel valide : $[X]

Meilleur modèle (taux validation) : [modèle]"
```

### Étape 8 : Suite

```
"Que veux-tu faire ensuite ?
- /visuel : générer un nouveau visuel
- /visuel-batch : générer des variations
- /meta-creative-test : A/B tester les meilleurs visuels
- /meta-campaign : utiliser les visuels dans une campagne
- /brief : modifier le brief créatif"
```

## Règles

- TOUJOURS afficher un tableau recapitulatif avant les actions en masse
- TOUJOURS demander confirmation pour les actions en masse
- TOUJOURS mettre a jour le statut dans Airtable apres chaque action
- TOUJOURS afficher l'image via Read quand on montre un visuel en detail
- NE PAS supprimer les enregistrements Airtable (garder l'historique)
- Les visuels rejetes restent visibles dans la galerie avec leur statut
- Maximum 10 mises a jour Airtable par appel (limitation API)
- Utiliser les valeurs EXACTES des singleSelect : Généré / Valide / Rejete / Exporte
