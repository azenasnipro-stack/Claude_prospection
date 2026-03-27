---
name: icebreaker
description: Generation de messages d'approche personnalises pour la prospection LinkedIn. Template valide par l'utilisateur, enrichissement contextuel, generation en masse.
trigger_keywords:
  - icebreaker
  - message
  - approche
  - premier message
  - accroche
  - generer message
  - ecrire message
  - messages linkedin
related_skills:
  - prospect
  - enrich
  - crm
  - sequence
  - onboarding
---

# Icebreaker Generator

Genere des messages d'approche personnalises pour chaque lead.

## Quand activer

- L'utilisateur tape `/icebreaker`
- L'utilisateur demande de generer des messages d'approche

## Pre-requis

TOUJOURS verifier AVANT de commencer :

```
1. Lire memory/operational/config.md -> section Template Icebreaker
   - Si contient "[A CONFIGURER]" -> "Ton template n'est pas configure. Lance /onboarding d'abord."
   - Sinon : extraire le template, les questions, les regles de ton

2. Lire memory/identity/persona.md
   - Extraire : nom, entreprise, offre, lien, ton de communication

3. Lire memory/identity/icp.md
   - Extraire : titres cibles, secteurs (pour adapter les questions)

4. Lire memory/operational/config.md
   - Extraire : Base ID, Table Leads ID
```

## Workflow

### Etape 1 : Selectionner les leads

```
"Pour quels leads tu veux generer des icebreakers ?

a) Tous les leads sans icebreaker ([X] leads)
b) Les leads prioritaires sans icebreaker (score > 70)
c) Les [X] derniers leads ajoutes
d) Un lead specifique (donne le nom)
e) Les leads d'un certain statut / secteur"
```

Recuperer via :
```
mcp__airtable__list_records(
  baseId, tableId,
  filterByFormula={Icebreaker} = "",
  sort=[{field: "Score ICP", direction: "desc"}]
)
```

### Etape 2 : Enrichissement contextuel (optionnel)

Pour chaque lead, tenter d'enrichir si Notes est vide :

```
Si on a l'entreprise :
  - mcp__linkedin__get_company_posts(company_name=entreprise)
  - Extraire les 2-3 derniers posts pour du contexte recent

Si on a le LinkedIn URL :
  - mcp__linkedin__get_person_profile(url=linkedin_url)
  - Extraire headline, bio, experience recente

En cas d'erreur auth :
  - mcp__linkedin__close_session() puis retenter
  - Si echec : generer sans enrichissement (pas bloquant)
```

### Etape 3 : Generer un exemple pour validation

**REGLE ABSOLUE : TOUJOURS montrer 1-2 exemples AVANT de generer en masse.**

```
"Voici un exemple d'icebreaker pour [Nom du lead] ([Titre], [Entreprise]) :

---
[Message complet genere selon le template]
---

Longueur : ~[X] mots

Ca te plait ? Tu veux ajuster ?
a) C'est parfait, genere pour tous les leads
b) Change le ton (plus familier / plus pro / plus court / plus long)
c) Change la question
d) Modifie le template entier"
```

### Etape 4 : Generation en masse

Apres validation :

```
Pour chaque lead :
  1. Lire le template depuis config.md section Template Icebreaker
  2. Remplacer {prenom} par le prenom du lead
  3. Generer le {contexte} personnalise :
     - Mentionner un element SPECIFIQUE du profil (pas de phrase generique)
     - Utiliser le ton defini dans persona.md
     - 1-2 phrases max
  4. Choisir la {question} la plus pertinente :
     - Selon le titre de poste du lead
     - Selon le secteur du lead
     - VARIER les questions (pas la meme pour tout le monde)
  5. Ajouter le pitch + CTA + lien depuis persona.md
  6. Assembler le message complet
```

### Etape 5 : Stocker dans Airtable

```
Pour chaque lead :
  mcp__airtable__update_records(
    baseId, tableId,
    records: [{
      id: record_id,
      fields: {
        "Icebreaker": message_complet,
        "Statut": "Contacte"  (optionnel, demander au user)
      }
    }]
  )
```

Max 10 records par appel.

### Etape 6 : Recapitulatif

```
"J'ai genere [X] icebreakers !

| # | Lead | Question utilisee | Longueur |
|---|------|-------------------|----------|
| 1 | ...  | ...               | ~X mots  |
| 2 | ...  | ...               | ~X mots  |
...

Tu les retrouves dans la colonne 'Icebreaker' de tes leads sur Airtable.

Prochaines etapes :
- /sequence : creer des relances automatiques
- /crm : voir et filtrer tes leads
- /prospect : chercher de nouveaux leads"
```

## Regles de generation

### Le CONTEXTE
- TOUJOURS mentionner un element SPECIFIQUE du profil
- Privilegier dans cet ordre :
  1. Post recent de l'entreprise ("j'ai vu que [entreprise] vient de [action]")
  2. Poste + entreprise ("je vois que tu diriges [entreprise]")
  3. Localisation ("en tant qu'entrepreneur a [ville]")
  4. Secteur ("dans le secteur [secteur]")
- EVITER : "ton parcours est impressionnant", "j'ai vu ton profil", phrases bateaux

### La QUESTION
- VARIER les questions entre les leads
- Adapter au profil :
  - CEO/Founder -> questions strategie de croissance
  - Commercial/BizDev -> questions outils de prospection
  - Consultant/Coach -> questions generation de clients
  - Marketing -> questions contenu et engagement
  - RH/Recrutement -> questions marque employeur
  - Tech/CTO -> questions automatisation

### Le TON
- Respecter le ton choisi dans persona.md
- "tutoiement familier" : "Salut {prenom}", style decontracte
- "vouvoiement professionnel" : "Bonjour {prenom}", style formel
- "tutoiement professionnel" : "Salut {prenom}", pro mais accessible

### VALIDATION
- JAMAIS generer en masse sans validation sur un exemple
- Si modifications demandees, les appliquer a TOUS les messages suivants
- Proposer de re-generer si insatisfait
