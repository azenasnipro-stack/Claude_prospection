---
description: Gestion du CRM Airtable unifié. Consulter, filtrer et mettre à jour les leads, campagnes, visuels et contenu. Stats et personnalisation.
---
# Gestion CRM Airtable

Gérer les leads, campagnes, visuels et contenu dans le CRM Airtable unifié.

## Quand activer

- L'utilisateur tape `/crm`
- L'utilisateur demande de voir, filtrer ou mettre à jour ses leads/campagnes

## Prérequis

```
1. Lire memory/operational/config.md
   - Si contient "[À CONFIGURER]" -> "Ton CRM n'est pas encore configuré. Lance /onboarding d'abord."
   - Sinon : extraire Base ID, Table IDs, champs disponibles
```

## Actions disponibles

Quand l'utilisateur lance `/crm`, proposer :

```
"Qu'est-ce que tu veux faire ?

1. Voir mes leads (avec filtres)
2. Mettre à jour des leads (statut, notes...)
3. Voir mes stats
4. Voir mes campagnes
5. Voir mes visuels
6. Personnaliser mon CRM (ajouter champs/tables)
7. Autre chose"
```

### 1. Voir les leads

```
"Tu veux filtrer comment ?
a) Tous les leads (derniers ajoutés)
b) Par statut (Nouveau, Contacté, Répondu, RDV, Client, Perdu)
c) Les leads sans icebreaker
d) Les leads prioritaires (score > 70)
e) Par secteur ou localisation
f) Filtre personnalisé"
```

Exécuter via :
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
- Score élevé : `{Score ICP} >= 70`
- Par secteur : `{Secteur} = "Tech / SaaS"`
- Par localisation : `SEARCH("Paris", {Localisation})`
- Combinées : `AND({Statut} = "Nouveau", {Score ICP} >= 70)`

Afficher dans un tableau lisible avec les colonnes pertinentes.

### 2. Mettre à jour des leads

```
"Quel(s) lead(s) tu veux mettre à jour ?
Donne-moi le nom ou dis 'tous les [filtre]'."
```

Puis :
```
"Qu'est-ce que tu veux changer ?
a) Statut -> [Nouveau / Contacté / Répondu / RDV / Client / Perdu]
b) Notes -> ajouter du texte
c) Icebreaker -> modifier ou régénérer
d) Dernier contact -> mettre à jour la date
e) Autre champ"
```

Exécuter via `mcp__airtable__update_records` (max 10 par appel).
TOUJOURS utiliser les valeurs EXACTES des singleSelect depuis config.md.

### 3. Voir les stats

Récupérer les leads et calculer :

```
"Voici tes stats :

LEADS :
- Total : [X] leads
- Par statut :
  Nouveau : [X] | Contacté : [X] | Répondu : [X]
  RDV : [X] | Client : [X] | Perdu : [X]
- Score moyen : [X]/100
- Leads prioritaires (score > 70) : [X]

PAR SECTEUR :
- [Secteur 1] : [X] leads
- [Secteur 2] : [X] leads

PAR LOCALISATION :
- [Ville 1] : [X] leads
- [Ville 2] : [X] leads

TAUX DE CONVERSION :
- Nouveau → Contacté : [X]%
- Contacté → Répondu : [X]%
- Répondu → RDV : [X]%
- RDV → Client : [X]%"
```

### 4. Voir les campagnes

```
mcp__airtable__list_records(
  baseId, tableId=campagnes_table_id,
  sort=[{field: "Date début", direction: "desc"}]
)
```

Afficher :
```
"Tes campagnes :

| Nom | Plateforme | Statut | Budget | Dépense | Clics | Conv. | ROAS |
|-----|-----------|--------|--------|---------|-------|-------|------|
| ... | Google Ads | Active | 500    | 120     | 45    | 3     | 2.5  |
| ... | Meta Ads  | Pause  | 300    | 300     | 200   | 8     | 3.2  |"
```

### 5. Voir les visuels

```
mcp__airtable__list_records(
  baseId, tableId=visuels_table_id,
  sort=[{field: "Date création", direction: "desc"}]
)
```

Afficher :
```
"Tes visuels :

| Nom | Campagne | Modèle | Format | Statut | Coût |
|-----|---------|--------|--------|--------|------|
| ... | ...     | flux-2 | square | Valide | $0.05|"
```

### 6. Personnaliser le CRM

```
"Tu veux personnaliser quoi ?
a) Ajouter un champ à une table
b) Modifier les options d'un champ existant
c) Voir la structure actuelle du CRM"
```

**Ajouter un champ** :
```
"À quelle table ? (Leads / Campagnes Ads / Visuels / Contenu)

Suggestions de champs populaires pour Leads :
- Température (Froid / Tiède / Chaud)
- Source détaillée (Recherche / Sales Nav / Groupe / Referral)
- Décision maker (Oui / Non)
- Budget estimé (number)

Ou dis-moi ce que tu veux et je le crée !"
```

Exécuter via `mcp__airtable__create_field`.
Mettre à jour `memory/operational/config.md` avec le nouveau champ.

## Règles

- TOUJOURS afficher les résultats de manière claire (tableaux)
- TOUJOURS confirmer avant de modifier plusieurs records
- TOUJOURS utiliser les valeurs EXACTES des singleSelect depuis config.md
- LIMITER les affichages à 20 records max, proposer de voir la suite
- NE PAS proposer de personnalisation non demandée
- METTRE À JOUR config.md après toute modification de structure
- Pour les stats, récupérer TOUS les leads puis calculer côté client (Airtable n'a pas de count/formula dans l'API)
