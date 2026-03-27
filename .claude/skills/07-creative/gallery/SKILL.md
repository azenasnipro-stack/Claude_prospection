---
name: gallery
description: Voir, filtrer, valider ou rejeter les visuels generes. Actions en masse et export.
trigger_keywords:
  - gallery
  - galerie
  - voir visuels
  - mes visuels
  - visuels generes
  - gerer visuels
related_skills:
  - visuel
  - visuel-batch
  - brief
  - meta-creative-test
---

# Visuel Gallery - Gestion des visuels generes

Voir, filtrer, valider/rejeter et exporter les visuels generes.

## Quand activer

- L'utilisateur tape `/gallery`
- L'utilisateur veut voir ou gerer ses visuels

## Pre-requis

```
1. Lire memory/operational/config.md -> Base ID Airtable, Table Visuels ID
   Si vide -> "Lance /onboarding d'abord pour configurer Airtable."

2. Verifier qu'il y a des visuels dans Airtable :
   mcp__airtable__list_records(baseId, tableId, maxRecords=1)
   Si vide -> "Aucun visuel trouve. Lance /visuel ou /visuel-batch pour en generer."
```

## Workflow

### Etape 1 : Filtres

```
"Bienvenue dans ta galerie de visuels !

Comment tu veux filtrer ?
a) Tous les visuels
b) Par campagne
c) Par statut (Genere / Valide / Rejete / Exporte)
d) Par modele (flux-2-pro / recraft-v4 / ideogram-v3 / nano-banana-pro / nano-banana-2)
e) Par format (square / landscape / story)
f) Les plus recents (10 derniers)"
```

### Etape 2 : Affichage en tableau

```
Recuperer les visuels filtres :
mcp__airtable__search_records(baseId, tableId, filterByFormula, sort)

"=== GALERIE VISUELS ===
Filtre : [filtre applique] | [X] visuels trouves

| # | Nom | Campagne | Modele | Format | Statut | Date |
|---|-----|----------|--------|--------|--------|------|
| 1 | [nom] | [camp] | [mod] | [fmt] | [stat] | [date] |
| 2 | [nom] | [camp] | [mod] | [fmt] | [stat] | [date] |
| ... |

Que veux-tu faire ?
a) Voir un visuel en detail (donne le numero)
b) Valider des visuels (ex: 1,3,5)
c) Rejeter des visuels (ex: 2,4)
d) Exporter les visuels valides
e) Changer le filtre
f) Actions en masse"
```

### Etape 3 : Vue detail

Quand l'utilisateur choisit un visuel :

```
"=== VISUEL #[N] ===

[Afficher l'image via Read du fichier local]

Nom : [nom]
Campagne : [campagne]
Modele : [modele]
Format : [format] ([dimensions])
Statut : [statut]
Cout : $[cout]
Date : [date]

Prompt utilise :
---
[prompt complet]
---

Actions :
a) Valider ce visuel
b) Rejeter ce visuel
c) Regenerer (meme prompt, nouveau resultat)
d) Modifier le prompt et regenerer
e) Retour a la galerie"
```

### Etape 4 : Validation / Rejet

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
- #1 : [nom] ([modele], [format])
- #3 : [nom] ([modele], [format])
- #5 : [nom] ([modele], [format])

Confirme ? (oui / non)"

Si oui :
mcp__airtable__update_records(baseId, tableId, [
  { id: id1, fields: { "Statut": "Valide" } },
  { id: id3, fields: { "Statut": "Valide" } },
  { id: id5, fields: { "Statut": "Valide" } }
])

"3 visuels valides !"
```

### Etape 5 : Export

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
1. Creer le dossier export/{campagne}/ si necessaire
2. Copier chaque visuel valide depuis generated/ vers export/
3. Mettre a jour le statut Airtable : "Exporte"

"[X] visuels exportes dans export/[campagne]/
Prets a utiliser dans tes campagnes !"
```

### Etape 6 : Actions en masse

```
"Actions en masse disponibles :

a) Valider TOUS les visuels d'une campagne
b) Rejeter TOUS les visuels d'un modele
c) Exporter TOUS les visuels valides
d) Supprimer les fichiers locaux des visuels rejetes
e) Regenerer tous les visuels rejetes (meme prompts)"

Note : "Supprimer" ne supprime que les fichiers locaux,
       les enregistrements Airtable sont conserves pour l'historique.
```

### Etape 7 : Statistiques

```
"=== STATS VISUELS ===

| Statut | Nombre | % |
|--------|--------|---|
| Genere | [X] | [X]% |
| Valide | [X] | [X]% |
| Rejete | [X] | [X]% |
| Exporte | [X] | [X]% |

Par modele :
| Modele | Total | Valides | Taux validation |
|--------|-------|---------|-----------------|
| flux-2-pro | [X] | [X] | [X]% |
| recraft-v4 | [X] | [X] | [X]% |
| ... |

Cout total depense : $[X]
Cout par visuel valide : $[X]

Meilleur modele (taux validation) : [modele]"
```

### Etape 8 : Suite

```
"Que veux-tu faire ensuite ?
- /visuel : generer un nouveau visuel
- /visuel-batch : generer des variations
- /meta-creative-test : A/B tester les meilleurs visuels
- /meta-campaign : utiliser les visuels dans une campagne
- /brief : modifier le brief creatif"
```

## Regles

- TOUJOURS afficher un tableau recapitulatif avant les actions en masse
- TOUJOURS demander confirmation pour les actions en masse
- TOUJOURS mettre a jour le statut dans Airtable apres chaque action
- TOUJOURS afficher l'image via Read quand on montre un visuel en detail
- NE PAS supprimer les enregistrements Airtable (garder l'historique)
- Les visuels rejetes restent visibles dans la galerie avec leur statut
- Maximum 10 mises a jour Airtable par appel (limitation API)
- Utiliser les valeurs EXACTES des singleSelect : Genere / Valide / Rejete / Exporte
