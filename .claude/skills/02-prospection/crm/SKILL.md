---
name: crm
description: Gestion du CRM Airtable unifie. Consulter, filtrer et mettre a jour les leads, campagnes, visuels et contenu. Stats et personnalisation.
trigger_keywords:
  - crm
  - airtable
  - leads
  - consulter
  - filtrer
  - mettre a jour
  - stats
  - statistiques
  - personnaliser
  - ajouter champ
related_skills:
  - prospect
  - enrich
  - score
  - icebreaker
  - onboarding
---

# Gestion CRM Airtable

Gerer les leads, campagnes, visuels et contenu dans le CRM Airtable unifie.

## Quand activer

- L'utilisateur tape `/crm`
- L'utilisateur demande de voir, filtrer ou mettre a jour ses leads/campagnes

## Pre-requis

```
1. Lire memory/operational/config.md
   - Si contient "[A CONFIGURER]" -> "Ton CRM n'est pas encore configure. Lance /onboarding d'abord."
   - Sinon : extraire Base ID, Table IDs, champs disponibles
```

## Actions disponibles

Quand l'utilisateur lance `/crm`, proposer :

```
"Qu'est-ce que tu veux faire ?

1. Voir mes leads (avec filtres)
2. Mettre a jour des leads (statut, notes...)
3. Voir mes stats
4. Voir mes campagnes
5. Voir mes visuels
6. Personnaliser mon CRM (ajouter champs/tables)
7. Autre chose"
```

### 1. Voir les leads

```
"Tu veux filtrer comment ?
a) Tous les leads (derniers ajoutes)
b) Par statut (Nouveau, Contacte, Interesse, Qualifie, Client, Perdu)
c) Les leads sans icebreaker
d) Les leads prioritaires (score > 70)
e) Par secteur ou localisation
f) Filtre personnalise"
```

Executer via :
```
mcp__airtable__list_records(
  baseId=config.base_id,
  tableId=config.leads_table_id,
  maxRecords=20,
  filterByFormula=formule,
  sort=[{field: "Score ICP", direction: "desc"}]
)
```

Formules utiles :
- Par statut : `{Statut} = "Nouveau"`
- Sans icebreaker : `{Icebreaker} = ""`
- Score eleve : `{Score ICP} >= 70`
- Par secteur : `{Secteur} = "Tech / SaaS"`
- Par localisation : `SEARCH("Paris", {Localisation})`
- Combinees : `AND({Statut} = "Nouveau", {Score ICP} >= 70)`

Afficher dans un tableau lisible avec les colonnes pertinentes.

### 2. Mettre a jour des leads

```
"Quel(s) lead(s) tu veux mettre a jour ?
Donne-moi le nom ou dis 'tous les [filtre]'."
```

Puis :
```
"Qu'est-ce que tu veux changer ?
a) Statut -> [Nouveau / Contacte / Interesse / Qualifie / Client / Perdu]
b) Notes -> ajouter du texte
c) Icebreaker -> modifier ou regenerer
d) Dernier contact -> mettre a jour la date
e) Autre champ"
```

Executer via `mcp__airtable__update_records` (max 10 par appel).
TOUJOURS utiliser les valeurs EXACTES des singleSelect depuis config.md.

### 3. Voir les stats

Recuperer les leads et calculer :

```
"Voici tes stats :

LEADS :
- Total : [X] leads
- Par statut :
  Nouveau : [X] | Contacte : [X] | Interesse : [X]
  Qualifie : [X] | Client : [X] | Perdu : [X]
- Score moyen : [X]/100
- Leads prioritaires (score > 70) : [X]

PAR SECTEUR :
- [Secteur 1] : [X] leads
- [Secteur 2] : [X] leads

PAR LOCALISATION :
- [Ville 1] : [X] leads
- [Ville 2] : [X] leads

TAUX DE CONVERSION :
- Nouveau → Contacte : [X]%
- Contacte → Interesse : [X]%
- Interesse → Qualifie : [X]%
- Qualifie → Client : [X]%"
```

### 4. Voir les campagnes

```
mcp__airtable__list_records(
  baseId, tableId=campagnes_table_id,
  sort=[{field: "Date debut", direction: "desc"}]
)
```

Afficher :
```
"Tes campagnes :

| Nom | Plateforme | Statut | Budget | Depense | Clics | Conv. | ROAS |
|-----|-----------|--------|--------|---------|-------|-------|------|
| ... | Google Ads | Active | 500    | 120     | 45    | 3     | 2.5  |
| ... | Meta Ads  | Pause  | 300    | 300     | 200   | 8     | 3.2  |"
```

### 5. Voir les visuels

```
mcp__airtable__list_records(
  baseId, tableId=visuels_table_id,
  sort=[{field: "Date creation", direction: "desc"}]
)
```

Afficher :
```
"Tes visuels :

| Nom | Campagne | Modele | Format | Statut | Cout |
|-----|---------|--------|--------|--------|------|
| ... | ...     | flux-2 | square | Valide | $0.05|"
```

### 6. Personnaliser le CRM

```
"Tu veux personnaliser quoi ?
a) Ajouter un champ a une table
b) Modifier les options d'un champ existant
c) Voir la structure actuelle du CRM"
```

**Ajouter un champ** :
```
"A quelle table ? (Leads / Campagnes Ads / Visuels / Contenu)

Suggestions de champs populaires pour Leads :
- Temperature (Froid / Tiede / Chaud)
- Source detaillee (Recherche / Sales Nav / Groupe / Referral)
- Decision maker (Oui / Non)
- Budget estime (number)

Ou dis-moi ce que tu veux et je le cree !"
```

Executer via `mcp__airtable__create_field`.
Mettre a jour `memory/operational/config.md` avec le nouveau champ.

## Regles

- TOUJOURS afficher les resultats de maniere claire (tableaux)
- TOUJOURS confirmer avant de modifier plusieurs records
- TOUJOURS utiliser les valeurs EXACTES des singleSelect depuis config.md
- LIMITER les affichages a 20 records max, proposer de voir la suite
- NE PAS proposer de personnalisation non demandee
- METTRE A JOUR config.md apres toute modification de structure
- Pour les stats, recuperer TOUS les leads puis calculer cote client (Airtable n'a pas de count/formula dans l'API)
