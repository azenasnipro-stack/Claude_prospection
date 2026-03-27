---
name: onboarding
description: Setup wizard fluide pour GTM Growth Brain. Une seule commande qui configure tout : MCPs, identite, CRM Airtable, et prepare l'utilisateur a prospecter.
trigger_keywords:
  - onboarding
  - setup
  - configuration
  - configurer
  - installer
  - initialiser
  - demarrer
  - commencer
related_skills:
  - prospect
  - crm
  - icebreaker
  - google-ads-setup
  - meta-ads-setup
  - brief
---

# Onboarding - Setup Wizard

Configure tout le Growth Brain en 3 etapes simples.
L'objectif : aller de zero a "pret a prospecter" en moins de 10 minutes.

## Quand activer

- Premiere utilisation du projet
- L'utilisateur tape `/onboarding`
- Les fichiers dans `memory/identity/` contiennent `[A CONFIGURER]`

## Avant de commencer

Lire `memory/brain.md`. Si l'utilisateur a deja fait un setup partiel, reprendre la ou il en est (ne pas refaire ce qui est deja fait).

---

## Phase 1 : Verification des MCPs (automatique)

Tester silencieusement les MCPs et afficher le resultat sous forme de tableau.

### Tests a executer

```
1. Airtable (obligatoire) : mcp__airtable__list_bases()
2. LinkedIn (obligatoire) : mcp__linkedin__search_people(keywords="test")
3. Google Ads (optionnel) : tenter mcp__google-ads__list_accounts()
4. Meta Ads (optionnel) : tenter un appel basique
5. n8n (optionnel) : mcp__n8n-mcp__n8n_health_check()
6. Resend (optionnel) : optionnel
7. PostHog (optionnel) : optionnel
```

### Affichage

```
Verification des connexions...

| Outil       | Statut        | Note                                    |
|-------------|---------------|-----------------------------------------|
| Airtable    | ok / manque   | Obligatoire - CRM et suivi              |
| LinkedIn    | ok / manque   | Obligatoire - Prospection               |
| Google Ads  | ok / optionnel| Configure plus tard via /google-ads-setup|
| Meta Ads    | ok / optionnel| Configure plus tard via /meta-ads-setup  |
| n8n         | ok / optionnel| Automatisation                          |
| Resend      | ok / optionnel| Emails                                  |
| PostHog     | ok / optionnel| Analytics                               |
```

### Si un MCP obligatoire manque -> STOP + guide

**Airtable manquant :**
```
Airtable n'est pas connecte. C'est le CRM qui stocke tous tes leads et campagnes.

Pour le configurer :
1. Va sur https://airtable.com/create/tokens
2. Cree un token avec les scopes : data.records:read, data.records:write, schema.bases:read, schema.bases:write
3. Ajoute AIRTABLE_API_KEY=[ton token] dans tes variables d'environnement
4. Relance Claude Code puis retape /onboarding
```

**LinkedIn manquant :**
```
LinkedIn n'est pas connecte. C'est l'outil qui cherche tes leads.

Pour le configurer :
1. Lance dans ton terminal : uvx linkedin-scraper-mcp --login
2. Connecte-toi a LinkedIn dans le navigateur qui s'ouvre
3. Relance Claude Code puis retape /onboarding
```

**Si les deux obligatoires sont OK -> passer a Phase 2.**

---

## Phase 2 : Contexte business (1 prompt conversationnel)

Afficher UN SEUL prompt ouvert pour recolter tout le contexte :

```
Parfait, les outils sont connectes !

Maintenant, parle-moi de ton business en quelques phrases :
1. Ton prenom et le nom de ton entreprise
2. Ce que tu vends ou proposes (en langage simple)
3. A qui tu vends (quel type de client, quel secteur, quelle zone geographique)
4. Ton lien principal (site, calendly, landing page...)

Reponds comme tu veux, je m'occupe de tout structurer.
```

### Apres la reponse de l'utilisateur

1. **Extraire les infos** et identifier ce qui manque eventuellement
2. **Si il manque une info critique** (pas de cible, pas d'offre), poser UNE SEULE question de suivi ciblee. NE PAS poser un questionnaire.
3. **Si les infos sont suffisantes**, afficher un resume et demander validation :

```
Voici ce que j'ai compris :

Toi : [Prenom] de [Entreprise]
Offre : [description courte de l'offre]
Clients cibles : [titres de poste] dans [secteurs] en [zone geographique]
Lien : [lien] (ou "pas encore de lien")

C'est bon ? (oui / a corriger)
```

### Sur validation, ecrire dans les fichiers memoire

**`memory/identity/persona.md`** : Prenom, entreprise, offre, lien, style de communication (defaut: tutoiement professionnel)

**`memory/identity/icp.md`** : Titres de poste, secteurs, localisation, taille d'entreprise (defaut: PME 1-200), criteres de qualification, exclusions, ET generer automatiquement 8-10 mots-cles de recherche LinkedIn en combinant titres + secteurs.

**`memory/identity/offer.md`** : Nom de l'offre, description, benefice principal, differenciateur (deduire du contexte)

**`memory/identity/brand.md`** : VALEURS PAR DEFAUT (pas de questions sur les couleurs/visuels a ce stade) :
- Style : Professionnel et epure
- Couleurs : Neutres (bleu, blanc, gris)
- Ton visuel : Clean et moderne
- Note : "Affinable via /brief quand tu voudras creer des visuels publicitaires"

**Template icebreaker par defaut** dans `memory/operational/config.md` :
Generer automatiquement un template base sur l'offre et la cible :
```
Salut {prenom},

{accroche contextuelle basee sur le profil}

Je travaille avec des [cible] sur [sujet de l'offre].

{question ouverte liee au probleme que l'offre resout}

[Prenom utilisateur]
[Lien si disponible]
```

---

## Phase 3 : Creation CRM Airtable (semi-auto)

```
Derniere etape : je cree ton CRM sur Airtable.
Tu as deja une base Airtable pour ce projet ?
a) Oui (donne-moi l'ID - tu le trouves dans l'URL : airtable.com/[ID]/...)
b) Non, je n'en ai pas
```

**Si b)** :
```
Pas de souci !
1. Va sur airtable.com
2. Clique sur "Start from scratch" pour creer une base vide
3. Copie l'ID qui apparait dans l'URL (ca ressemble a "appXXXXXXXXXXXXXX")
4. Donne-le moi et je m'occupe du reste.
```

**Si a) ou apres creation** : creer les 4 tables automatiquement.

### Tables a creer (PAS DE QUESTION sur la structure)

**Table Leads :**
- Nom complet (singleLineText, primary)
- Prenom (singleLineText)
- Titre de poste (singleLineText)
- Entreprise (singleLineText)
- Localisation (singleLineText)
- Secteur (singleLineText)
- LinkedIn URL (url)
- Email (email)
- Source (singleSelect : LinkedIn, Google, Meta, Email, Referral)
- Statut (singleSelect : Nouveau, Contacte, Interesse, Qualifie, Client, Perdu)
- Score ICP (number)
- Icebreaker (multilineText)
- Notes (multilineText)
- Dernier contact (date)
- Date d'ajout (date)

**Table Campagnes Ads :**
- Nom (singleLineText, primary)
- Plateforme (singleSelect : Google Ads, Meta Ads)
- Statut (singleSelect : Brouillon, Active, En pause, Terminee)
- Budget (number)
- Depense (number)
- Impressions (number)
- Clics (number)
- Conversions (number)
- ROAS (number)
- Date debut (date)
- Date fin (date)
- Notes (multilineText)

**Table Visuels :**
- Nom (singleLineText, primary)
- Campagne (singleLineText)
- Prompt (multilineText)
- Modele (singleSelect : flux-2-pro, recraft-v4, ideogram-v3, nano-banana-pro, nano-banana-2)
- Format (singleSelect : square, landscape, story)
- Dimensions (singleLineText)
- Statut (singleSelect : Genere, Valide, Rejete, Exporte)
- Image (multipleAttachments)
- Cout (number)
- Date creation (date)

**Table Contenu :**
- Titre (singleLineText, primary)
- Type (singleSelect : Post LinkedIn, Carousel, Email, Ad Copy)
- Statut (singleSelect : Brouillon, Publie, Planifie)
- Contenu (multilineText)
- Plateforme (singleLineText)
- Date publication (date)

### Apres creation

Enregistrer TOUS les IDs (base + tables) dans `memory/operational/config.md`.
Confirmer : "CRM cree ! 4 tables : Leads, Campagnes Ads, Visuels, Contenu."

---

## Phase 4 : Resume et go

```
Ton Growth Brain est pret !

PROFIL : [Prenom] - [Entreprise]
OFFRE : [description courte]
CIBLE : [titres] en [secteurs] ([zone])
CRM : 4 tables creees sur Airtable
CONNEXIONS : LinkedIn [ok], Airtable [ok], Google Ads [optionnel], Meta Ads [optionnel]

Pour commencer, je te recommande :
1. /prospect - chercher tes premiers leads sur LinkedIn
2. /icebreaker - generer des messages d'approche personnalises
3. /brief - definir tes couleurs et ton style visuel (quand tu voudras faire des pubs)

Tu peux aussi taper /brain-status a tout moment pour voir l'etat complet.
```

Mettre a jour `memory/brain.md` :
- Cocher les elements configures (Persona, ICP, Offre, Brand, CRM)
- Mettre a jour le contexte rapide avec prenom, entreprise, cible

Demander : "Quelque chose a corriger ?"
- Si oui -> corriger les fichiers memoire et re-afficher le resume
- Si non -> terminer

---

## Regles

1. **Conversationnel, pas interrogatoire** : Phase 2 = un prompt ouvert, pas 15 questions une par une
2. **Questions de suivi ciblees** : si il manque une info, poser UNE question precise, pas un formulaire
3. **Valeurs par defaut intelligentes** : brand = pro/neutre, icebreaker = auto-genere, taille = PME
4. **Pas de brief creatif dans l'onboarding** : les couleurs et le style visuel c'est `/brief`
5. **Pas de template icebreaker manuel** : generer automatiquement, affinable via `/icebreaker`
6. **Tables Airtable sans question** : creer automatiquement les 4 tables, pas de choix de structure
7. **Francais et tutoiement** toujours
8. **Si setup partiel** : lire brain.md et reprendre la ou ca s'est arrete
9. **Sauvegarder au fur et a mesure** : ecrire dans les fichiers memoire apres chaque phase, pas tout a la fin
