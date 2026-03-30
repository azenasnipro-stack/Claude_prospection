<div align="center">

# 🚀 Claude Growth OS

**Ton assistant marketing complet, directement dans le terminal.**

Prospection LinkedIn, Google Ads, Meta Ads, visuels IA, cold email, contenu — tout automatise avec Claude Code.

[![45 commandes](https://img.shields.io/badge/commandes-45-blue)]() [![7 MCPs](https://img.shields.io/badge/MCPs-7-green)]() [![8 playbooks](https://img.shields.io/badge/playbooks-8-orange)]()

</div>

---

## ⚡ Quickstart

```bash
git clone [URL_DU_REPO] Growth
cd Growth
claude
# Puis tape :
/onboarding
```

Le wizard configure tout en 5 minutes : connexions, profil, ICP, CRM.

---

## 🎯 Ce que tu peux faire

| Commande | Description |
|----------|-------------|
| `/prospect` | Trouver des leads qualifies sur LinkedIn |
| `/icebreaker` | Messages d'approche personnalises |
| `/cold-email` | Cold emails via Gmail |
| `/visuel` | Generer un visuel publicitaire avec l'IA |
| `/google-campaign` | Creer une campagne Google Ads |
| `/meta-campaign` | Creer une campagne Meta (Facebook/Instagram) |
| `/post` | Ecrire un post LinkedIn optimise |
| `/video` | Generer une video publicitaire (Veo 3.1) |
| `/dashboard` | Voir toutes tes metriques en un coup d'oeil |
| `/crm` | Consulter et gerer ton CRM Airtable |

> **+35 autres commandes** couvrant tout ton funnel : strategie, contenu, analytics, veille concurrentielle...

---

## 🔗 Pipelines

Enchaine les commandes pour des workflows complets :

```
Prospection LinkedIn    /prospect → /enrich → /score → /icebreaker → /crm
Cold Outbound           /research → /prospect → /icebreaker → /cold-email → /sequence → /followup → /report
Content Engine          /content-plan → /post → /carousel → /repurpose → /ad-copy → /dashboard
Lancement Google Ads    /google-keywords → /ad-copy → /google-campaign → /google-perf
Lancement Meta Ads      /brief → /visuel-batch → /meta-targeting → /meta-campaign → /meta-perf
Full Funnel             /positioning → /content-plan → /google-campaign → /meta-campaign → /sequence → /report
```

Les guides detailles de chaque pipeline sont dans le dossier `playbooks/`.

---

## 🛠 Installation

### Prerequis

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installe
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
2. Cree un token avec les scopes : `data.records:read`, `data.records:write`, `schema.bases:read`, `schema.bases:write`
3. Ajoute-le dans tes variables d'environnement : `AIRTABLE_API_KEY`

### Outils recommandes

| Outil | Usage | Installation |
|-------|-------|-------------|
| **OpenRouter** | Visuels et videos IA (gratuit avec Gemini Flash) | Cle API sur [openrouter.ai/keys](https://openrouter.ai/keys) |
| **gws / Gmail** | Cold email via Gmail | `npm install -g @anthropic-ai/gws-cli && gws auth login` |
| **Google Ads** | Campagnes Google | `pip install mcp-google-ads` puis `/google-ads-setup` |
| **Meta Ads** | Campagnes Facebook/Instagram | Via [pipeboard.co](https://pipeboard.co) puis `/meta-ads-setup` |
| **Canva** | Miniatures YouTube | Via [canva.com/ai-connector](https://www.canva.com/ai-connector/) |

---

## 📋 Toutes les commandes

<details>
<summary><strong>Systeme</strong> (3)</summary>

| Commande | Description |
|----------|-------------|
| `/onboarding` | Setup wizard complet |
| `/memory-save` | Sauvegarder les apprentissages |
| `/brain-status` | Dashboard de l'etat du systeme |

</details>

<details>
<summary><strong>Strategie</strong> (4)</summary>

| Commande | Description |
|----------|-------------|
| `/roadmap` | Plan de croissance 90 jours |
| `/icp` | Definir le profil client ideal |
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
| `/crm` | Gerer le CRM Airtable |

</details>

<details>
<summary><strong>Outbound</strong> (4)</summary>

| Commande | Description |
|----------|-------------|
| `/icebreaker` | Messages d'approche personnalises |
| `/cold-email` | Cold emails personnalises via Gmail |
| `/sequence` | Sequences multi-touch |
| `/followup` | Relances intelligentes |

</details>

<details>
<summary><strong>Contenu</strong> (5)</summary>

| Commande | Description |
|----------|-------------|
| `/post` | Posts LinkedIn |
| `/carousel` | Carrousels LinkedIn |
| `/content-plan` | Calendrier editorial |
| `/repurpose` | Transformer un contenu en multi-format |
| `/ad-copy` | Textes publicitaires Google/Meta |

</details>

<details>
<summary><strong>Google Ads</strong> (5)</summary>

| Commande | Description |
|----------|-------------|
| `/google-ads-setup` | Connecter Google Ads |
| `/google-campaign` | Creer/modifier une campagne |
| `/google-keywords` | Recherche de mots-cles |
| `/google-perf` | Analyser les performances |
| `/google-optimize` | Recommandations d'optimisation |

</details>

<details>
<summary><strong>Meta Ads</strong> (5)</summary>

| Commande | Description |
|----------|-------------|
| `/meta-ads-setup` | Connecter Meta Business |
| `/meta-campaign` | Creer/modifier une campagne |
| `/meta-targeting` | Definir les audiences |
| `/meta-perf` | Analyser les performances |
| `/meta-creative-test` | A/B test de visuels |

</details>

<details>
<summary><strong>Visuels et Videos IA</strong> (6)</summary>

| Commande | Description |
|----------|-------------|
| `/visuel` | Generer un visuel publicitaire |
| `/visuel-batch` | Generer des visuels en lot |
| `/video` | Generer une video publicitaire (Veo 3.1) |
| `/thumbnail` | Creer une miniature YouTube (Canva) |
| `/gallery` | Gerer les visuels generes |
| `/brief` | Definir le brief creatif |

</details>

<details>
<summary><strong>Analytics</strong> (3)</summary>

| Commande | Description |
|----------|-------------|
| `/dashboard` | Tableau de bord unifie |
| `/report` | Rapport cross-canal |
| `/weekly` | Revue hebdomadaire |

</details>

<details>
<summary><strong>Intelligence marche</strong> (4)</summary>

| Commande | Description |
|----------|-------------|
| `/research` | Recherche d'entreprise |
| `/market-scan` | Scanner un segment marche |
| `/signals` | Detecter les signaux d'achat |
| `/veille` | Veille multi-sources (Web, Reddit, X, YouTube, HN, Product Hunt...) |

</details>

---

## 🧠 Memoire persistante

Le systeme memorise tout entre les sessions :

- **Qui tu es** — ton profil, ton offre, ton style
- **Qui tu cibles** — ton ICP, tes mots-cles, tes exclusions
- **Ce que tu sais** — frameworks, lecons, concurrents
- **Ce que tu fais** — config technique, templates, campagnes
- **Tes resultats** — syntheses hebdo, revues trimestrielles

Lance `/memory-save` en fin de session pour persister les apprentissages.

---

## 📁 Structure du projet

```
Growth/
├── CLAUDE.md                 # Cerveau principal
├── .mcp.json                 # Config des 7 MCPs
├── .claude/commands/         # 45 commandes
├── memory/                   # Memoire persistante
│   ├── brain.md              # Index principal
│   ├── identity/             # Profil + ICP, marque, offre
│   ├── knowledge/            # Frameworks, lecons, concurrents
│   ├── operational/          # Config, templates, campagnes
│   └── synthesis/            # Syntheses hebdo/trimestrielles
├── playbooks/                # Pipelines end-to-end
├── templates/                # Templates reutilisables
└── generated/                # Visuels generes (gitignore)
```

---

## ❓ FAQ

<details>
<summary><strong>Ca marche sans Google Ads ni Meta Ads ?</strong></summary>

Oui. Les MCPs Google Ads et Meta Ads sont optionnels. Tu peux commencer avec juste LinkedIn + Airtable et ajouter les ads plus tard.

</details>

<details>
<summary><strong>Combien coutent les visuels IA ?</strong></summary>

Gratuit avec Gemini Flash via OpenRouter. Gemini Pro est disponible pour une qualite superieure (payant).

</details>

<details>
<summary><strong>Je peux envoyer des cold emails ?</strong></summary>

Oui, via Gmail avec la commande `/cold-email`. Il faut configurer gws (Google Workspace CLI). Limites : 100 emails/jour (Gmail gratuit), 1500/jour (Workspace).

</details>

<details>
<summary><strong>Je peux generer des videos ?</strong></summary>

Oui, via la commande `/video` qui utilise Veo 3.1 (alpha) via OpenRouter.

</details>

<details>
<summary><strong>Je peux utiliser mon Airtable existant ?</strong></summary>

Oui. L'onboarding peut creer les tables dans une base existante. Il te faudra juste l'ID de la base.

</details>

<details>
<summary><strong>C'est en francais ?</strong></summary>

Oui, tout est en francais. Les commandes, les messages, la memoire. Le tutoiement est utilise par defaut.

</details>

---

## 🚀 Tu veux aller plus loin ?

Claude Growth OS, c'est un exemple de ce qu'on peut construire avec le vibe coding et Claude Code.

**Si tu veux apprendre a creer des micro-SaaS rentables** — ou si tu as une idee de projet et que tu veux en discuter — reserve un appel avec moi :

<div align="center">

### [📞 Reserver un appel gratuit](https://form.nokode-academy.com/appel-kreator)

*On discute de ton idee, de ton projet, et de comment le lancer.*

</div>

---

<div align="center">

Built with ❤️ par [Pierre Evrard](https://www.linkedin.com/in/pierre-evrard-dashboard/)

</div>
