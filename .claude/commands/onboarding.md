---
description: Setup wizard fluide pour Claude Growth OS. Une seule commande qui configure tout : MCPs, identité, CRM Airtable, et prépare l'utilisateur à prospecter.
---
# Onboarding - Setup Wizard

Configure tout Claude Growth OS en 3 étapes simples.
L'objectif : aller de zéro à "prêt à prospecter" en moins de 10 minutes.

## Quand activer

- Première utilisation du projet
- L'utilisateur tape `/onboarding`
- Les fichiers dans `memory/identity/` contiennent `[À CONFIGURER]`

## Avant de commencer

Lire `memory/brain.md`. Si l'utilisateur a déjà fait un setup partiel, reprendre là où il en est (ne pas refaire ce qui est déjà fait).

---

## Phase 1 : Vérification des connexions (automatique)

Tester silencieusement les outils et afficher le résultat sous forme de tableau.

### Tests à exécuter

```
1. Airtable (obligatoire) : mcp__airtable__list_bases()
2. LinkedIn (obligatoire) : mcp__linkedin__search_people(keywords="test")
3. OpenRouter (recommandé) : curl -s -H "Authorization: Bearer $OPENROUTER_API_KEY" https://openrouter.ai/api/v1/models | head -1
4. gws / Gmail (optionnel) : tenter mcp__gws__gmail_list ou équivalent
5. Google Ads (optionnel) : tenter mcp__google-ads__list_accounts()
6. Meta Ads (optionnel) : tenter un appel basique
7. Firecrawl (optionnel) : tenter mcp__firecrawl__scrape_url(url="https://example.com") ou vérifier $FIRECRAWL_API_KEY
8. Apify (optionnel) : tenter mcp__apify__list_actors(search="linkedin") ou vérifier $APIFY_API_KEY
9. Cal.com (optionnel) : vérifier $CAL_API_KEY et $CAL_USERNAME existent
```

### Affichage

```
Vérification des connexions...

| Outil       | Statut        | Note                                    |
|-------------|---------------|-----------------------------------------|
| Airtable    | ok / manque   | Obligatoire - CRM et suivi              |
| LinkedIn    | ok / manque   | Obligatoire - Prospection               |
| OpenRouter  | ok / manque   | Recommandé - Visuels IA                 |
| Gmail (gws) | ok / optionnel| Cold email via Gmail                    |
| Google Ads  | ok / optionnel| Configure plus tard via /google-ads-setup|
| Meta Ads    | ok / optionnel| Configure plus tard via /meta-ads-setup  |
| Firecrawl   | ok / optionnel| Web scraping avancé (500 pages gratuites)|
| Apify       | ok / optionnel| Scrapers spécialisés ($5 crédits gratuits)|
| Cal.com     | ok / optionnel| Prise de RDV automatisée (gratuit)       |
```

### Si un MCP obligatoire manque -> STOP + guide

**Airtable manquant :**
```
Airtable n'est pas connecté. C'est le CRM qui stocke tous tes contacts et campagnes.

Pour le configurer (5 minutes) :

1. Crée un compte Airtable gratuit sur https://airtable.com (si pas déjà fait)

2. Crée une nouvelle base vierge nommée "Claude Growth OS"
   - Clique sur "Start from scratch"
   - Renomme la base en "Claude Growth OS"

3. Crée un token API :
   - Va sur https://airtable.com/create/tokens
   - Clique "Create new token"
   - Nom du token : "Claude Code"
   - Scopes (coche ces 6 cases) :
     * data.records:read
     * data.records:write
     * data.recordComments:read
     * data.recordComments:write
     * schema.bases:read
     * schema.bases:write
   - Access : sélectionne uniquement la base "Claude Growth OS"
   - Clique "Create token"
   - Copie la clé (elle commence par "pat...")

4. Ajoute AIRTABLE_API_KEY=[ta clé pat...] dans tes variables d'environnement

5. Relance Claude Code puis retape /onboarding
```

**LinkedIn manquant :**
```
LinkedIn n'est pas connecté. C'est l'outil qui cherche tes leads.

Pour le configurer :
1. Lance dans ton terminal : uvx linkedin-scraper-mcp --login
2. Connecte-toi à LinkedIn dans le navigateur qui s'ouvre
3. Relance Claude Code puis retape /onboarding
```

**OpenRouter manquant (pas bloquant mais recommandé) :**
```
OpenRouter n'est pas configuré. Tu en auras besoin pour générer des visuels.

Pour le configurer :
1. Va sur https://openrouter.ai/keys
2. Crée une clé API
3. Ajoute OPENROUTER_API_KEY=[ta clé] dans tes variables d'environnement
4. Tu pourras le configurer plus tard, on continue !
```

**Si les deux obligatoires sont OK -> passer à Phase 2.**

---

## Phase 2 : Contexte business (1 prompt conversationnel)

Afficher UN SEUL prompt ouvert pour récolter tout le contexte :

```
Parfait, les outils sont connectés !

Maintenant, parle-moi de ton business en quelques phrases :
1. Ton prénom et le nom de ton entreprise
2. Ce que tu vends ou proposes (en langage simple)
3. À qui tu vends (quel type de client, quel secteur, quelle zone géographique)
4. Ton lien principal (site, calendly, landing page...)

Réponds comme tu veux, je m'occupe de tout structurer.
```

### Après la réponse de l'utilisateur

1. **Extraire les infos** et identifier ce qui manque éventuellement
2. **S'il manque une info critique** (pas de cible, pas d'offre), poser UNE SEULE question de suivi ciblée. NE PAS poser un questionnaire.
3. **Si les infos sont suffisantes**, afficher un résumé et demander validation :

```
Voici ce que j'ai compris :

Toi : [Prenom] de [Entreprise]
Offre : [description courte de l'offre]
Clients cibles : [titres de poste] dans [secteurs] en [zone géographique]
Lien : [lien] (ou "pas encore de lien")

C'est bon ? (oui / à corriger)
```

### Sur validation, écrire dans les fichiers mémoire

**`memory/identity/persona.md`** : Écrire TOUT dans ce fichier unique :
- Section Identité : Prénom, entreprise, offre, lien, style de communication (défaut: tutoiement professionnel)
- Section Client Idéal (ICP) : Titres de poste, secteurs, localisation, taille d'entreprise (défaut: PME 1-200), critères de qualification, exclusions, ET générer automatiquement 8-10 mots-clés de recherche LinkedIn en combinant titres + secteurs.

**NOTE** : Il n'y a PAS de fichier `icp.md` séparé. Tout est dans `persona.md`.

**`memory/identity/offer.md`** : Nom de l'offre, description, bénéfice principal, différenciateur (déduire du contexte)

**`memory/identity/brand.md`** : VALEURS PAR DÉFAUT (pas de questions sur les couleurs/visuels à ce stade) :
- Style : Professionnel et épuré
- Couleurs : Neutres (bleu, blanc, gris)
- Ton visuel : Clean et moderne
- Note : "Affinable via /brief quand tu voudras créer des visuels publicitaires"

**Template icebreaker par défaut** dans `memory/operational/config.md` :
Générer automatiquement un template basé sur l'offre et la cible :
```
Salut {prenom},

{accroche contextuelle basée sur le profil}

Je travaille avec des [cible] sur [sujet de l'offre].

{question ouverte liée au problème que l'offre résout}

[Prenom utilisateur]
[Lien si disponible]
```

---

## Phase 3 : Création CRM Airtable (automatique)

### Étape 3.1 : Trouver la base "Claude Growth OS"

```
Dernière étape : je crée ton CRM sur Airtable.
Je cherche ta base "Claude Growth OS"...
```

1. Lister les bases existantes :
```
mcp__airtable__list_bases()
```

2. Chercher automatiquement la base nommée "Claude Growth OS" dans les résultats.

3. **Si trouvée** : utiliser son `baseId` et confirmer :
```
Base "Claude Growth OS" trouvée (appXXX...). Je vais y créer les tables du CRM.
```

4. **Si non trouvée** : demander à l'utilisateur de la créer :
```
Je ne trouve pas de base nommée "Claude Growth OS" sur ton compte Airtable.

Crée-la maintenant :
1. Va sur https://airtable.com
2. Clique "Start from scratch"
3. Renomme la base en "Claude Growth OS"
4. Vérifie que ton token API (créé à l'étape précédente) a bien accès à cette base
5. Dis-moi quand c'est fait, je retente !
```

5. Récupérer le `baseId` de la base "Claude Growth OS".

### Étape 3.2 : Créer les 4 tables (PAS DE QUESTION sur la structure)

Structure minimale : 36 champs au total. Chaque champ doit être utile au quotidien.

**IMPORTANT** : `mcp__airtable__create_table` crée la table AVEC le champ primary. Les autres champs doivent être ajoutés un par un via `mcp__airtable__create_field`.

**Table 1 : Contacts**
```
mcp__airtable__create_table(
  baseId,
  name: "Contacts",
  description: "CRM - Leads et contacts",
  fields: [
    {"name": "Nom complet", "type": "singleLineText", "description": "Nom complet du contact"},
    {"name": "Entreprise", "type": "singleLineText"},
    {"name": "Titre de poste", "type": "singleLineText"},
    {"name": "LinkedIn URL", "type": "url"},
    {"name": "Email", "type": "email"},
    {"name": "Source", "type": "singleSelect", "options": {"choices": [{"name": "LinkedIn"}, {"name": "Google Ads"}, {"name": "Meta Ads"}, {"name": "Cold Email"}, {"name": "Referral"}, {"name": "Inbound"}]}},
    {"name": "Statut", "type": "singleSelect", "options": {"choices": [{"name": "Nouveau"}, {"name": "Contacté"}, {"name": "Répondu"}, {"name": "RDV"}, {"name": "Client"}, {"name": "Perdu"}]}},
    {"name": "Prenom", "type": "singleLineText"},
    {"name": "Secteur", "type": "singleLineText"},
    {"name": "Localisation", "type": "singleLineText"},
    {"name": "Score ICP", "type": "number", "options": {"precision": 0}},
    {"name": "Icebreaker", "type": "multilineText"},
    {"name": "Dernier contact", "type": "date", "options": {"dateFormat": {"name": "iso"}}},
    {"name": "Date ajout", "type": "date", "options": {"dateFormat": {"name": "iso"}}},
    {"name": "Prochaine action", "type": "singleLineText"},
    {"name": "Notes", "type": "multilineText"}
  ]
)
-> Sauvegarder le tableId retourné
```

**Table 2 : Campagnes**
```
mcp__airtable__create_table(
  baseId,
  name: "Campagnes",
  description: "Campagnes publicitaires Google et Meta",
  fields: [
    {"name": "Nom", "type": "singleLineText", "description": "Nom de la campagne"},
    {"name": "Plateforme", "type": "singleSelect", "options": {"choices": [{"name": "Google Ads"}, {"name": "Meta Ads"}]}},
    {"name": "Statut", "type": "singleSelect", "options": {"choices": [{"name": "Active"}, {"name": "En pause"}, {"name": "Terminée"}]}},
    {"name": "Budget", "type": "number", "options": {"precision": 2}},
    {"name": "Dépense", "type": "number", "options": {"precision": 2}},
    {"name": "Impressions", "type": "number", "options": {"precision": 0}},
    {"name": "Clics", "type": "number", "options": {"precision": 0}},
    {"name": "Conversions", "type": "number", "options": {"precision": 0}}
  ]
)
-> Sauvegarder le tableId retourné
```

**Table 3 : Visuels**
```
mcp__airtable__create_table(
  baseId,
  name: "Visuels",
  description: "Visuels générés par IA",
  fields: [
    {"name": "Nom", "type": "singleLineText", "description": "Nom du visuel"},
    {"name": "Type", "type": "singleSelect", "options": {"choices": [{"name": "Image"}]}},
    {"name": "Prompt", "type": "multilineText"},
    {"name": "Format", "type": "singleSelect", "options": {"choices": [{"name": "square"}, {"name": "landscape"}, {"name": "story"}]}},
    {"name": "Statut", "type": "singleSelect", "options": {"choices": [{"name": "Généré"}, {"name": "Validé"}, {"name": "Rejeté"}]}},
    {"name": "Fichier", "type": "multipleAttachments"},
    {"name": "Date création", "type": "date", "options": {"dateFormat": {"name": "iso"}}}
  ]
)
-> Sauvegarder le tableId retourné
```

**Table 4 : Contenu**
```
mcp__airtable__create_table(
  baseId,
  name: "Contenu",
  description: "Posts, carrousels, emails et ad copy",
  fields: [
    {"name": "Titre", "type": "singleLineText", "description": "Titre du contenu"},
    {"name": "Type", "type": "singleSelect", "options": {"choices": [{"name": "Post LinkedIn"}, {"name": "Carousel"}, {"name": "Cold Email"}, {"name": "Ad Copy"}]}},
    {"name": "Statut", "type": "singleSelect", "options": {"choices": [{"name": "Brouillon"}, {"name": "Planifié"}, {"name": "Publié"}]}},
    {"name": "Contenu", "type": "multilineText"},
    {"name": "Date publication", "type": "date", "options": {"dateFormat": {"name": "iso"}}}
  ]
)
-> Sauvegarder le tableId retourné
```

### Étape 3.3 : Sauvegarder les IDs dans config.md

Mettre à jour `memory/operational/config.md` section Airtable avec les vrais IDs :

```
## Airtable

- **Base ID** : [baseId retourné]
- **Table Contacts ID** : [tableId retourné pour Contacts]
- **Table Campagnes ID** : [tableId retourné pour Campagnes]
- **Table Visuels ID** : [tableId retourné pour Visuels]
- **Table Contenu ID** : [tableId retourné pour Contenu]
```

Confirmer : "CRM créé ! 4 tables : Contacts, Campagnes, Visuels, Contenu."

---

## Phase 4 : Résumé et go

```
Claude Growth OS est prêt !

PROFIL : [Prenom] - [Entreprise]
OFFRE : [description courte]
CIBLE : [titres] en [secteurs] ([zone])
CRM : 4 tables créées sur Airtable (36 champs)
CONNEXIONS : LinkedIn [ok], Airtable [ok], OpenRouter [ok/à configurer], Gmail [ok/optionnel], Google Ads [optionnel], Meta Ads [optionnel], Firecrawl [ok/optionnel], Apify [ok/optionnel], Cal.com [ok/optionnel]

Pour commencer, je te recommande :
1. /prospect - chercher tes premiers leads sur LinkedIn
2. /icebreaker - générer des messages d'approche personnalisés
3. /cold-email - envoyer des emails de prospection via Gmail
4. /brief - définir tes couleurs et ton style visuel (quand tu voudras faire des pubs)

Tu peux aussi taper /brain-status à tout moment pour voir l'état complet.
```

Mettre à jour `memory/brain.md` :
- Cocher les éléments configurés (Persona+ICP, Offre, Brand, CRM)
- Mettre à jour le contexte rapide avec prénom, entreprise, cible

Demander : "Quelque chose à corriger ?"
- Si oui -> corriger les fichiers mémoire et ré-afficher le résumé
- Si non -> terminer

---

## Règles

1. **Conversationnel, pas interrogatoire** : Phase 2 = un prompt ouvert, pas 15 questions une par une
2. **Questions de suivi ciblées** : s'il manque une info, poser UNE question précise, pas un formulaire
3. **Valeurs par défaut intelligentes** : brand = pro/neutre, icebreaker = auto-généré, taille = PME
4. **Pas de brief créatif dans l'onboarding** : les couleurs et le style visuel c'est `/brief`
5. **Pas de template icebreaker manuel** : générer automatiquement, affinable via `/icebreaker`
6. **Tables Airtable sans question** : créer automatiquement les 4 tables, pas de choix de structure
7. **Français et tutoiement** toujours
8. **Si setup partiel** : lire brain.md et reprendre là où ça s'est arrêté
9. **Sauvegarder au fur et à mesure** : écrire dans les fichiers mémoire après chaque phase, pas tout à la fin
