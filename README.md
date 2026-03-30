<div align="center">

# Claude Growth OS

**Ton assistant marketing complet, directement dans le terminal.**

Prospection LinkedIn, Google Ads, Meta Ads, visuels IA, cold email, contenu, veille concurrentielle — tout automatisé avec Claude Code.

[![43 commandes](https://img.shields.io/badge/commandes-43-blue)]() [![9 MCPs](https://img.shields.io/badge/MCPs-9-green)]() [![8 playbooks](https://img.shields.io/badge/playbooks-8-orange)]() [![Créé avec ❤️](https://img.shields.io/badge/créé%20avec-%E2%9D%A4%EF%B8%8F-red)](https://www.linkedin.com/in/pierre-evrard-dashboard/)

</div>

---

## Quickstart

```bash
git clone [URL_DU_REPO] Growth
cd Growth
claude
# Puis tape :
/onboarding
```

Le wizard configure tout en 5 minutes : connexions, profil, ICP, CRM.

---

## Ce que tu peux faire

| Commande | Description |
|----------|-------------|
| `/prospect` | Trouver des leads qualifiés sur LinkedIn |
| `/icebreaker` | Messages d'approche personnalisés |
| `/cold-email` | Cold emails via Gmail |
| `/visuel` | Générer un visuel publicitaire avec l'IA |
| `/google-campaign` | Créer une campagne Google Ads |
| `/meta-campaign` | Créer une campagne Meta (Facebook/Instagram) |
| `/post` | Écrire un post LinkedIn optimisé |
| `/dashboard` | Voir toutes tes métriques en un coup d'oeil |
| `/crm` | Consulter et gérer ton CRM Airtable |

> **+34 autres commandes** couvrant tout ton funnel : stratégie, contenu, analytics, veille concurrentielle...

---

## Pipelines

Enchaîne les commandes pour des workflows complets :

```
Prospection LinkedIn    /prospect -> /enrich -> /score -> /icebreaker -> /crm
Cold Outbound           /research -> /prospect -> /icebreaker -> /cold-email -> /sequence -> /followup -> /report
Content Engine          /content-plan -> /post -> /carousel -> /repurpose -> /ad-copy -> /dashboard
Lancement Google Ads    /google-keywords -> /ad-copy -> /google-campaign -> /google-perf
Lancement Meta Ads      /brief -> /visuel-batch -> /meta-targeting -> /meta-campaign -> /meta-perf
Creative Production     /brief -> /ad-copy -> /visuel-batch -> /gallery -> /meta-creative-test
Full Funnel             /positioning -> /content-plan -> /google-campaign -> /meta-campaign -> /sequence -> /report
Weekly Growth Ritual    /weekly -> /dashboard -> /google-perf -> /meta-perf -> /memory-save -> /roadmap
```

Les guides détaillés de chaque pipeline sont dans le dossier `playbooks/`.

---

## Installation

### Prérequis

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installé
- Un compte [Airtable](https://airtable.com) (gratuit)
- Un compte [LinkedIn](https://linkedin.com)

### MCPs obligatoires

**LinkedIn MCP :**

```bash
pip install linkedin-scraper-mcp
```

Ajouter ton cookie LinkedIn `li_at` dans les variables d'environnement.

**Airtable MCP :**

```bash
# Le MCP Airtable s'installe automatiquement via npx
# Tu as juste besoin d'un token API Airtable
```

1. Va sur https://airtable.com/create/tokens
2. Crée un token avec les scopes : `data.records:read`, `data.records:write`, `schema.bases:read`, `schema.bases:write`
3. Ajoute-le dans tes variables d'environnement : `AIRTABLE_API_KEY`

### Outils recommandés

| Outil | Usage | Installation |
|-------|-------|-------------|
| **OpenRouter** | Visuels IA (gratuit avec Gemini Flash) | Clé API sur [openrouter.ai/keys](https://openrouter.ai/keys) |
| **gws / Gmail** | Cold email via Gmail | `npm install -g @anthropic-ai/gws-cli && gws auth login` |
| **Google Ads** | Campagnes Google | `pip install mcp-google-ads` puis `/google-ads-setup` |
| **Meta Ads** | Campagnes Facebook/Instagram | Via [pipeboard.co](https://pipeboard.co) puis `/meta-ads-setup` |
| **Canva** | Miniatures YouTube | Via [canva.com/ai-connector](https://www.canva.com/ai-connector/) |

### Outils optionnels

| Outil | Usage | Installation |
|-------|-------|-------------|
| **Firecrawl** | Web scraping intelligent | Clé API sur [firecrawl.dev](https://firecrawl.dev) (500 pages gratuites) |
| **Apify** | Scrapers spécialisés (LinkedIn, Crunchbase...) | Clé API sur [apify.com](https://console.apify.com/account/integrations) ($5/mois gratuit) |
| **Cal.com** | Prise de RDV automatisée | Clé API sur [cal.com](https://app.cal.com/settings/developer/api-keys) (gratuit) |

### Configuration

```bash
# Copie le fichier d'exemple et remplis tes clés
cp .env.example .env
```

Toutes les variables sont documentées dans `.env.example`.

---

## Toutes les commandes

<details>
<summary><strong>Système</strong> (3)</summary>

| Commande | Description |
|----------|-------------|
| `/onboarding` | Setup wizard complet |
| `/memory-save` | Sauvegarder les apprentissages |
| `/brain-status` | Dashboard de l'état du système |

</details>

<details>
<summary><strong>Stratégie</strong> (4)</summary>

| Commande | Description |
|----------|-------------|
| `/roadmap` | Plan de croissance 90 jours |
| `/icp` | Définir le profil client idéal |
| `/positioning` | Positionnement et proposition de valeur |
| `/audit` | Analyser un concurrent |

</details>

<details>
<summary><strong>Prospection LinkedIn</strong> (4)</summary>

| Commande | Description |
|----------|-------------|
| `/prospect` | Chercher des leads sur LinkedIn |
| `/enrich` | Enrichir les profils des leads |
| `/score` | Scorer et prioriser les leads |
| `/crm` | Gérer le CRM Airtable |

</details>

<details>
<summary><strong>Outbound</strong> (4)</summary>

| Commande | Description |
|----------|-------------|
| `/icebreaker` | Messages d'approche personnalisés |
| `/cold-email` | Cold emails personnalisés via Gmail |
| `/sequence` | Séquences multi-touch |
| `/followup` | Relances intelligentes |

</details>

<details>
<summary><strong>Contenu</strong> (5)</summary>

| Commande | Description |
|----------|-------------|
| `/post` | Posts LinkedIn |
| `/carousel` | Carrousels LinkedIn |
| `/content-plan` | Calendrier éditorial |
| `/repurpose` | Transformer un contenu en multi-format |
| `/ad-copy` | Textes publicitaires Google/Meta |

</details>

<details>
<summary><strong>Google Ads</strong> (5)</summary>

| Commande | Description |
|----------|-------------|
| `/google-ads-setup` | Connecter Google Ads |
| `/google-campaign` | Créer/modifier une campagne |
| `/google-keywords` | Recherche de mots-clés |
| `/google-perf` | Analyser les performances |
| `/google-optimize` | Recommandations d'optimisation |

</details>

<details>
<summary><strong>Meta Ads</strong> (5)</summary>

| Commande | Description |
|----------|-------------|
| `/meta-ads-setup` | Connecter Meta Business |
| `/meta-campaign` | Créer/modifier une campagne |
| `/meta-targeting` | Définir les audiences |
| `/meta-perf` | Analyser les performances |
| `/meta-creative-test` | A/B test de visuels |

</details>

<details>
<summary><strong>Visuels IA</strong> (5)</summary>

| Commande | Description |
|----------|-------------|
| `/visuel` | Générer un visuel publicitaire |
| `/visuel-batch` | Générer des visuels en lot |
| `/thumbnail` | Créer une miniature YouTube (Canva) |
| `/gallery` | Gérer les visuels générés |
| `/brief` | Définir le brief créatif |

</details>

<details>
<summary><strong>Analytics</strong> (3)</summary>

| Commande | Description |
|----------|-------------|
| `/dashboard` | Tableau de bord unifié |
| `/report` | Rapport cross-canal |
| `/weekly` | Revue hebdomadaire |

</details>

<details>
<summary><strong>Intelligence marché</strong> (4)</summary>

| Commande | Description |
|----------|-------------|
| `/research` | Recherche d'entreprise |
| `/market-scan` | Scanner un segment marché |
| `/signals` | Détecter les signaux d'achat |
| `/veille` | Veille multi-sources (Web, Reddit, X, YouTube, HN, Product Hunt...) |

</details>

---

## Auto-Routing

Pas besoin de mémoriser les commandes. Décris simplement ce que tu veux en langage naturel :

- *"Trouve-moi des leads dans le SaaS"* -> active `/prospect`
- *"Écris un post sur le bootstrapping"* -> active `/post`
- *"C'est quoi les perfs de ma campagne Google ?"* -> active `/google-perf`
- *"Relance les leads qui n'ont pas répondu"* -> active `/followup`

Claude détecte l'intention et active la bonne commande automatiquement.

---

## Mémoire persistante

Le système mémorise tout entre les sessions :

- **Qui tu es** — ton profil, ton offre, ton style
- **Qui tu cibles** — ton ICP, tes mots-clés, tes exclusions
- **Ce que tu sais** — frameworks, leçons, concurrents
- **Ce que tu fais** — config technique, templates, campagnes
- **Tes résultats** — synthèses hebdo, revues trimestrielles

Lance `/memory-save` en fin de session pour persister les apprentissages.

---

## Structure du projet

```
Growth/
├── CLAUDE.md                 # Cerveau principal (instructions Claude Code)
├── .mcp.json                 # Config des 9 MCPs
├── .env.example              # Variables d'environnement
├── .claude/commands/         # 43 commandes
├── memory/                   # Mémoire persistante
│   ├── brain.md              # Index principal
│   ├── identity/             # Profil + ICP, marque, offre
│   ├── knowledge/            # Frameworks, leçons, concurrents
│   ├── operational/          # Config, templates, campagnes
│   └── synthesis/            # Synthèses hebdo/trimestrielles
├── playbooks/                # 8 pipelines end-to-end
├── templates/                # Templates réutilisables
└── generated/                # Visuels générés (gitignore)
```

---

## FAQ

<details>
<summary><strong>Ça marche sans Google Ads ni Meta Ads ?</strong></summary>

Oui. Les MCPs Google Ads et Meta Ads sont optionnels. Tu peux commencer avec juste LinkedIn + Airtable et ajouter les ads plus tard.

</details>

<details>
<summary><strong>Combien coûtent les visuels IA ?</strong></summary>

Gratuit avec Gemini Flash via OpenRouter.

</details>

<details>
<summary><strong>Je peux envoyer des cold emails ?</strong></summary>

Oui, via Gmail avec la commande `/cold-email`. Il faut configurer gws (Google Workspace CLI). Limites : 100 emails/jour (Gmail gratuit), 1500/jour (Workspace).

</details>

<details>
<summary><strong>Je peux utiliser mon Airtable existant ?</strong></summary>

Oui. L'onboarding peut créer les tables dans une base existante. Il te faudra juste l'ID de la base.

</details>

<details>
<summary><strong>C'est en français ?</strong></summary>

Oui, tout est en français. Les commandes, les messages, la mémoire. Le tutoiement est utilisé par défaut.

</details>

<details>
<summary><strong>Les MCPs optionnels sont vraiment optionnels ?</strong></summary>

Oui. Firecrawl, Apify et Cal.com enrichissent l'expérience mais ne sont jamais requis. Le système utilise des fallbacks automatiques (WebSearch, LinkedIn MCP, proposition manuelle de dates) quand ils ne sont pas connectés.

</details>

---

## Tu veux aller plus loin ?

Claude Growth OS, c'est un exemple de ce qu'on peut construire avec le vibe coding et Claude Code.

**Si tu veux apprendre à créer des micro-SaaS rentables** — ou si tu as une idée de projet et que tu veux en discuter — réserve un appel avec moi :

<div align="center">

### [Réserver un appel gratuit](https://form.nokode-academy.com/appel-kreator)

*On discute de ton idée, de ton projet, et de comment le lancer.*

</div>

---

## Licence

MIT

---

<div align="center">

Créé avec ❤️ par [Pierre Evrard](https://www.linkedin.com/in/pierre-evrard-dashboard/)

</div>
