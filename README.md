# GTM Growth Brain

> Automatise et optimise tout ton marketing avec Claude Code.

Lance des campagnes Google Ads et Meta Ads, cree des visuels publicitaires, prospecte sur LinkedIn, et suis tes leads - tout depuis ton terminal.

## Ce que tu peux faire

| Commande | Description |
|----------|-------------|
| `/onboarding` | Setup wizard complet (5 min) |
| `/prospect` | Trouver des leads qualifies sur LinkedIn |
| `/icebreaker` | Generer des messages d'approche personnalises |
| `/crm` | Consulter et gerer ton CRM Airtable |
| `/google-campaign` | Creer une campagne Google Ads |
| `/meta-campaign` | Creer une campagne Meta (Facebook/Instagram) |
| `/visuel` | Generer un visuel publicitaire avec l'IA |
| `/post` | Ecrire un post LinkedIn optimise |
| `/dashboard` | Voir toutes tes metriques en un coup d'oeil |

Et 33 autres commandes pour couvrir tout ton funnel marketing.

## Installation

### Prerequis

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installe
- Un compte [Airtable](https://airtable.com) (gratuit)
- Un compte [LinkedIn](https://linkedin.com)

### Etape 1 : Cloner le repo

```bash
git clone [URL_DU_REPO] Growth
cd Growth
```

### Etape 2 : Configurer les MCPs obligatoires

**LinkedIn MCP :**

```bash
# Installer le MCP LinkedIn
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

### Etape 3 : Configurer les MCPs optionnels

**Google Ads** (pour les campagnes Google) :

```bash
pip install mcp-google-ads
```

Tu auras besoin de :
- Developer Token Google Ads
- Client ID et Client Secret (OAuth2)
- Refresh Token
- Login Customer ID

Guide detaille : lance `/google-ads-setup` apres l'onboarding.

**Meta Ads** (pour les campagnes Facebook/Instagram) :

Pas d'installation locale requise. C'est un MCP distant via pipeboard.co.

Tu auras besoin de :
- Un compte Pipeboard (https://pipeboard.co)
- Un token d'acces Meta Business

Guide detaille : lance `/meta-ads-setup` apres l'onboarding.

**Autres MCPs optionnels :**

| MCP | Usage | Quand l'installer |
|-----|-------|-------------------|
| n8n | Automatisation de workflows | Quand tu veux automatiser des taches repetitives |
| Resend | Emails transactionnels | Quand tu veux envoyer des cold emails |
| PostHog | Analytics avancees | Quand tu veux tracker des metriques detaillees |

### Etape 4 : Lancer l'onboarding

```bash
claude
# Puis tape :
/onboarding
```

Le wizard va :
1. Verifier tes connexions MCP
2. Te poser des questions sur ton profil et ton offre
3. Definir ton client ideal (ICP)
4. Configurer ton identite de marque
5. Creer ton template de message d'approche
6. Creer ton CRM Airtable avec 4 tables

## Les 42 commandes

### Systeme
| Commande | Description |
|----------|-------------|
| `/onboarding` | Setup wizard complet |
| `/memory-save` | Sauvegarder les apprentissages |
| `/brain-status` | Dashboard de l'etat du systeme |

### Strategie
| Commande | Description |
|----------|-------------|
| `/gtm-roadmap` | Plan GTM 90 jours |
| `/icp` | Definir le profil client ideal |
| `/positioning` | Positionnement et proposition de valeur |
| `/audit` | Analyser un concurrent |

### Prospection LinkedIn
| Commande | Description |
|----------|-------------|
| `/prospect` | Chercher des leads sur LinkedIn |
| `/enrich` | Enrichir les profils des leads |
| `/score` | Scorer et prioriser les leads |
| `/crm` | Gerer le CRM Airtable |

### Outbound
| Commande | Description |
|----------|-------------|
| `/icebreaker` | Messages d'approche personnalises |
| `/sequence` | Sequences multi-touch |
| `/cold-email` | Emails a froid via Resend |
| `/followup` | Relances intelligentes |

### Contenu
| Commande | Description |
|----------|-------------|
| `/post` | Posts LinkedIn |
| `/carousel` | Carrousels LinkedIn |
| `/content-plan` | Calendrier editorial |
| `/repurpose` | Transformer un contenu en multi-format |
| `/ad-copy` | Textes publicitaires Google/Meta |

### Google Ads
| Commande | Description |
|----------|-------------|
| `/google-ads-setup` | Connecter Google Ads |
| `/google-campaign` | Creer/modifier une campagne |
| `/google-keywords` | Recherche de mots-cles |
| `/google-perf` | Analyser les performances |
| `/google-optimize` | Recommandations d'optimisation |

### Meta Ads
| Commande | Description |
|----------|-------------|
| `/meta-ads-setup` | Connecter Meta Business |
| `/meta-campaign` | Creer/modifier une campagne |
| `/meta-targeting` | Definir les audiences |
| `/meta-perf` | Analyser les performances |
| `/meta-creative-test` | A/B test de visuels |

### Visuels (IA)
| Commande | Description |
|----------|-------------|
| `/visuel` | Generer un visuel publicitaire |
| `/visuel-batch` | Generer des visuels en lot |
| `/gallery` | Gerer les visuels generes |
| `/brief` | Definir le brief creatif |

### Analytics
| Commande | Description |
|----------|-------------|
| `/dashboard` | Tableau de bord unifie |
| `/report` | Rapport cross-canal |
| `/weekly` | Revue hebdomadaire |

### Automatisation
| Commande | Description |
|----------|-------------|
| `/workflow` | Creer des workflows n8n |
| `/email-campaign` | Campagnes email Resend |
| `/trigger` | Triggers automatises |

### Intelligence marche
| Commande | Description |
|----------|-------------|
| `/research` | Recherche d'entreprise |
| `/market-scan` | Scanner un segment marche |
| `/signals` | Detecter les signaux d'achat |

## Pipelines (enchainements)

Tu peux enchainer les commandes pour des workflows complets :

**Prospection LinkedIn :**
`/icp` → `/prospect` → `/enrich` → `/score` → `/icebreaker` → `/crm`

**Cold Outbound :**
`/research` → `/cold-email` → `/sequence` → `/followup` → `/report`

**Content Engine :**
`/content-plan` → `/post` → `/carousel` → `/repurpose` → `/ad-copy` → `/dashboard`

**Lancement Google Ads :**
`/icp` → `/google-keywords` → `/ad-copy` → `/google-campaign` → `/google-perf`

**Lancement Meta Ads :**
`/icp` → `/brief` → `/visuel-batch` → `/meta-targeting` → `/meta-campaign` → `/meta-perf`

**Production creative :**
`/brief` → `/ad-copy` → `/visuel-batch` → `/gallery` → `/meta-creative-test`

**Full Funnel Campaign :**
`/positioning` → `/content-plan` → `/google-campaign` → `/meta-campaign` → `/workflow` → `/email-campaign` → `/report`

**Rituel hebdomadaire :**
`/weekly` → `/dashboard` → `/google-perf` → `/meta-perf` → `/memory-save` → `/gtm-roadmap`

Les guides detailles de chaque pipeline sont dans le dossier `playbooks/`.

## Structure du projet

```
Growth/
├── CLAUDE.md                 # Cerveau principal
├── .mcp.json                 # Config des 9 MCPs
├── .claude/skills/           # 42 skills (commandes)
├── memory/                   # Memoire persistante
│   ├── brain.md              # Index principal
│   ├── identity/             # Ton profil, ICP, marque, offre
│   ├── knowledge/            # Frameworks, lecons, concurrents
│   ├── operational/          # Config, templates, campagnes
│   └── synthesis/            # Syntheses hebdo/trimestrielles
├── playbooks/                # Pipelines end-to-end
├── templates/                # Templates reutilisables
└── generated/                # Visuels generes (gitignore)
```

## Memoire persistante

Le systeme memorise tout entre les sessions :
- **Qui tu es** : ton profil, ton offre, ton style
- **Qui tu cibles** : ton ICP, tes mots-cles, tes exclusions
- **Ce que tu sais** : frameworks, lecons, concurrents
- **Ce que tu fais** : config technique, templates, campagnes
- **Tes resultats** : syntheses hebdo, revues trimestrielles

Lance `/memory-save` en fin de session pour persister les apprentissages.

## FAQ

**Q: Ca marche sans Google Ads ni Meta Ads ?**
Oui. Les MCPs Google Ads et Meta Ads sont optionnels. Tu peux commencer avec juste LinkedIn + Airtable et ajouter les ads plus tard.

**Q: Combien coutent les visuels IA ?**
Entre $0.04 et $0.15 par visuel selon le modele. Les modeles disponibles : flux-2-pro ($0.055), recraft-v4 ($0.04), ideogram-v3 ($0.05).

**Q: Je peux utiliser mon Airtable existant ?**
Oui. L'onboarding peut creer les tables dans une base existante. Il te faudra juste l'ID de la base.

**Q: C'est en francais ?**
Oui, tout est en francais. Les commandes, les messages, la memoire. Le tutoiement est utilise par defaut.
