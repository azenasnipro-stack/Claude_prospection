---
description: Génération de messages d'approche personnalisés pour la prospection LinkedIn. Template valide par l'utilisateur, enrichissement contextuel, génération en masse.
---
# Icebreaker Generator

Génère des messages d'approche personnalisés pour chaque lead.

## Quand activer

- L'utilisateur tape `/icebreaker`
- L'utilisateur demande de générer des messages d'approche

## Prérequis

TOUJOURS vérifier AVANT de commencer :

```
1. Lire memory/operational/config.md -> section Template Icebreaker
   - Si contient "[À CONFIGURER]" -> "Ton template n'est pas configuré. Lance /onboarding d'abord."
   - Sinon : extraire le template, les questions, les règles de ton

2. Lire memory/identity/persona.md
   - Extraire : nom, entreprise, offre, lien, ton de communication

3. Lire memory/identity/persona.md (section Client Idéal)
   - Extraire : titres cibles, secteurs (pour adapter les questions)

4. Lire memory/operational/config.md
   - Extraire : Base ID, Table Contacts ID
```

## Workflow

### Étape 1 : Sélectionner les leads

```
"Pour quels leads tu veux générer des icebreakers ?

a) Tous les leads sans icebreaker ([X] leads)
b) Les leads prioritaires sans icebreaker (score > 70)
c) Les [X] derniers leads ajoutes
d) Un lead spécifique (donne le nom)
e) Les leads d'un certain statut / secteur"
```

Récupérer via :
```
mcp__airtable__list_records(
  baseId, tableId,
  filterByFormula={Icebreaker} = "",
  sort=[{field: "Score ICP", direction: "desc"}]
)
```

### Étape 2 : Enrichissement contextuel (optionnel)

Pour chaque lead, tenter d'enrichir si Notes est vide :

```
Si on a l'entreprise :
  - mcp__linkedin__get_company_posts(company_name=entreprise)
  - Extraire les 2-3 derniers posts pour du contexte recent

Si on a le LinkedIn URL :
  - mcp__linkedin__get_person_profile(url=linkedin_url)
  - Extraire headline, bio, experience récente

En cas d'erreur auth :
  - mcp__linkedin__close_session() puis retenter
  - Si échec : générer sans enrichissement (pas bloquant)
```

### Étape 3 : Générer un exemple pour validation

**REGLE ABSOLUE : TOUJOURS montrer 1-2 exemples AVANT de générer en masse.**

```
"Voici un exemple d'icebreaker pour [Nom du lead] ([Titre], [Entreprise]) :

---
[Message complet généré selon le template]
---

Longueur : ~[X] mots

Ça te plait ? Tu veux ajuster ?
a) C'est parfait, généré pour tous les leads
b) Change le ton (plus familier / plus pro / plus court / plus long)
c) Change la question
d) Modifie le template entier"
```

### Étape 4 : Génération en masse

Après validation :

```
Pour chaque lead :
  1. Lire le template depuis config.md section Template Icebreaker
  2. Remplacer {prenom} par le prenom du lead
  3. Générer le {contexte} personnalisé :
     - Mentionner un élément SPECIFIQUE du profil (pas de phrase générique)
     - Utiliser le ton défini dans persona.md
     - 1-2 phrases max
  4. Choisir la {question} la plus pertinente :
     - Selon le titre de poste du lead
     - Selon le secteur du lead
     - VARIER les questions (pas la même pour tout le monde)
  5. Ajouter le pitch + CTA + lien depuis persona.md
  6. Assembler le message complet
```

### Étape 5 : Stocker dans Airtable

```
Pour chaque lead :
  mcp__airtable__update_records(
    baseId, tableId,
    records: [{
      id: record_id,
      fields: {
        "Icebreaker": message_complet,
        "Statut": "Contacté"  (optionnel, demander au user)
      }
    }]
  )
```

Max 10 records par appel.

### Étape 6 : Récapitulatif

```
"J'ai généré [X] icebreakers !

| # | Lead | Question utilisée | Longueur |
|---|------|-------------------|----------|
| 1 | ...  | ...               | ~X mots  |
| 2 | ...  | ...               | ~X mots  |
...

Tu les retrouves dans la colonne 'Icebreaker' de tes leads sur Airtable.

Prochaines étapes :
- /sequence : créer des relances automatiques
- /crm : voir et filtrer tes leads
- /prospect : chercher de nouveaux leads"
```

## Règles de génération

### Le CONTEXTE
- TOUJOURS mentionner un élément SPECIFIQUE du profil
- Privilégier dans cet ordre :
  1. Post récent de l'entreprise ("j'ai vu que [entreprise] vient de [action]")
  2. Poste + entreprise ("je vois que tu diriges [entreprise]")
  3. Localisation ("en tant qu'entrepreneur a [ville]")
  4. Secteur ("dans le secteur [secteur]")
- ÉVITER : "ton parcours est impressionnant", "j'ai vu ton profil", phrases bateaux

### La QUESTION
- VARIER les questions entre les leads
- Adapter au profil :
  - CEO/Founder -> questions stratégie de croissance
  - Commercial/BizDev -> questions outils de prospection
  - Consultant/Coach -> questions génération de clients
  - Marketing -> questions contenu et engagement
  - RH/Recrutement -> questions marque employeur
  - Tech/CTO -> questions automatisation

### Le TON
- Respecter le ton choisi dans persona.md
- "tutoiement familier" : "Salut {prenom}", style décontracté
- "vouvoiement professionnel" : "Bonjour {prenom}", style formel
- "tutoiement professionnel" : "Salut {prenom}", pro mais accessible

### VALIDATION
- JAMAIS générer en masse sans validation sur un exemple
- Si modifications demandées, les appliquer a TOUS les messages suivants
- Proposer de re-générer si insatisfait
