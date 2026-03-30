---
description: Veille multi-sources sur n'importe quel sujet. Scanne Web, Reddit, Twitter/X, Product Hunt, GitHub, Hacker News, LinkedIn, YouTube, newsletters, et médias tech. 3 niveaux de profondeur.
---
# Veille - Recherche multi-sources

Système de veille complet qui scanne les meilleures sources internet pour collecter, synthétiser et contextualiser l'information sur n'importe quel sujet.

## Quand activer

- L'utilisateur tape `/veille`
- L'utilisateur veut faire de la veille, du monitoring, ou une recherche approfondie sur un sujet
- L'utilisateur demande "qu'est-ce qui se dit sur [sujet]", "les tendances de [sujet]", "veille sur [sujet]"

## Prérequis

```
Aucune configuration requise.
- WebSearch et WebFetch sont des outils natifs de Claude Code
- LinkedIn MCP est déjà connecté (optionnel, enrichit la veille)
- Firecrawl MCP (optionnel) - scraping web avancé, remplace WebFetch quand connecté
- Apify MCP (optionnel) - scrapers spécialisés pour données structurées

Si l'utilisateur a un ICP/offre configurés :
- Lire memory/identity/persona.md (section Client Idéal) -> pour contextualiser les opportunités
- Lire memory/identity/offer.md -> pour identifier les angles pertinents
```

## Workflow

### Étape 1 : Définir la veille

```
"Sur quel sujet tu veux faire ta veille ?

Exemples :
- Un sujet tech : 'IA générative marketing', 'no-code 2025'
- Un concurrent : 'Lemlist', 'HubSpot'
- Un marché : 'SaaS B2B France', 'coaching entrepreneurs'
- Une tendance : 'social selling LinkedIn', 'outbound automation'

Et quel niveau de profondeur ?

a) Rapide (5 min) - 5 sources principales, synthèse express
b) Approfondie (15 min) - Toutes les sources, analyse détaillée (Recommandé)
c) Exhaustive (30 min) - Toutes les sources + scraping détaillé des meilleurs contenus"
```

### Étape 2 : Scan multi-sources

Adapter les sources selon le niveau de profondeur choisi.

**RAPIDE (5 sources) :**
```
1. Web général :
   WebSearch("[sujet] 2025")
   WebSearch("[sujet] tendances actualités")

2. Reddit :
   WebSearch("site:reddit.com [sujet]")

3. LinkedIn :
   mcp__linkedin__search_people(keywords="[sujet]")

4. Hacker News (si sujet tech) :
   WebFetch("https://hn.algolia.com/api/v1/search?query=[sujet]&tags=story")

5. Product Hunt (si sujet produit/outil) :
   WebSearch("site:producthunt.com [sujet]")
```

**APPROFONDIE (toutes sources) :**
```
Tout ce qui est dans RAPIDE, plus :

6. Twitter/X :
   WebSearch("site:twitter.com OR site:x.com [sujet]")

7. GitHub :
   WebSearch("site:github.com [sujet]")

8. YouTube :
   WebSearch("site:youtube.com [sujet] 2025")

9. Newsletters :
   WebSearch("site:substack.com OR site:beehiiv.com [sujet]")

10. Médias tech :
    WebSearch("[sujet] site:techcrunch.com OR site:theverge.com OR site:wired.com")

11. LinkedIn approfondi :
    mcp__linkedin__get_company_posts(company_name) pour les entreprises clés
    mcp__linkedin__search_people(keywords="[sujet] founder OR CEO")

12. IndieHackers :
    WebSearch("site:indiehackers.com [sujet]")
```

**EXHAUSTIVE (toutes sources + scraping détaillé) :**
```
Tout ce qui est dans APPROFONDIE, plus :

- Si Firecrawl connecté : mcp__firecrawl__scrape_url sur les 5-10 meilleurs articles (meilleure extraction que WebFetch)
- Si Firecrawl non connecté : WebFetch sur les 5-10 meilleurs articles trouvés
- WebFetch sur les threads Reddit les plus pertinents (top 3)
- WebFetch sur les posts Substack les plus intéressants
- Si Apify connecté : mcp__apify__run_actor pour des données structurées :
  - "apify/google-maps-scraper" si sujet lié à des entreprises locales
  - "apify/crunchbase-scraper" si sujet lié à des startups/levées de fonds
- Analyse croisée des sources pour identifier les patterns
- Recherche de niches : WebSearch("[sujet] underrated OR overlooked OR emerging")
- Forums spécialisés : WebSearch("site:quora.com OR site:stackoverflow.com [sujet]")
- Recherche académique si pertinent : WebSearch("[sujet] research paper 2025")
```

**IMPORTANT :** Paralléliser les recherches autant que possible pour gagner du temps.

### Étape 3 : Rapport de veille

```
"=== VEILLE : [sujet] ===
Date : [date] | Profondeur : [rapide/approfondie/exhaustive]
Sources scannées : [nombre]

--- SYNTHÈSE (3 points clés) ---

1. [Point clé 1 - le plus important/surprenant]
2. [Point clé 2 - la tendance dominante]
3. [Point clé 3 - l'opportunité identifiée]

--- ACTUALITÉS & ARTICLES ---

| Source | Titre | Date | Pertinence |
|--------|-------|------|------------|
| [source] | [titre] | [date] | Haute |
| [source] | [titre] | [date] | Moyenne |

Résumé des articles clés :
- [Article 1] : [résumé en 2-3 lignes]
- [Article 2] : [résumé en 2-3 lignes]

--- DISCUSSIONS COMMUNAUTAIRES ---

Reddit :
- r/[subreddit] : [titre] ([X] upvotes) - [résumé du thread]
- r/[subreddit] : [titre] ([X] upvotes) - [résumé]

Hacker News :
- [titre] ([X] points) - [résumé de la discussion]
- [titre] ([X] points) - [résumé]

Twitter/X :
- @[user] : [tweet résumé] ([engagement])
- @[user] : [tweet résumé] ([engagement])

IndieHackers :
- [titre] - [résumé de la discussion]

--- PRODUITS & OUTILS ---

Product Hunt :
- [produit] : [tagline] ([X] upvotes, [date])
- [produit] : [tagline] ([X] upvotes, [date])

GitHub :
- [repo] ([X] stars) : [description]
- [repo] ([X] stars) : [description]

--- YOUTUBE ---

- [chaîne] : '[titre vidéo]' ([X] vues, [date]) - [résumé]
- [chaîne] : '[titre vidéo]' ([X] vues, [date]) - [résumé]

--- NEWSLETTERS ---

Substack/Beehiiv :
- [newsletter] : '[titre]' - [résumé]
- [newsletter] : '[titre]' - [résumé]

--- LINKEDIN ---

Posts et prises de position :
- [nom] ([poste, entreprise]) : [résumé du post] ([X] réactions)
- [nom] ([poste, entreprise]) : [résumé du post] ([X] réactions)

--- TENDANCES IDENTIFIÉES ---

1. [Tendance 1] : [explication + sources qui la confirment]
2. [Tendance 2] : [explication + sources]
3. [Tendance 3] : [explication + sources]

--- SIGNAUX FAIBLES ---

Éléments émergents détectés dans peu de sources mais potentiellement importants :
- [Signal 1] : [source + pourquoi c'est intéressant]
- [Signal 2] : [source + analyse]

--- OPPORTUNITÉS POUR TOI ---

Basé sur ton ICP ([résumé]) et ton offre ([résumé]) :

1. [Opportunité 1] : [comment l'exploiter concrètement]
   Action : [commande suggérée]

2. [Opportunité 2] : [comment l'exploiter]
   Action : [commande suggérée]

3. [Opportunité 3] : [comment l'exploiter]
   Action : [commande suggérée]"
```

**NOTE :** Adapter les sections au sujet. Si c'est un sujet non-tech, retirer GitHub/HackerNews. Si c'est un concurrent, ajouter une section comparative. Omettre les sections pour lesquelles aucun résultat n'a été trouvé.

### Étape 4 : Sauvegarde

```
Créer le dossier memory/knowledge/veille/ si nécessaire.

Sauvegarder dans memory/knowledge/veille/[sujet-slug]-[YYYY-MM-DD].md :

---
sujet: [sujet]
date: [YYYY-MM-DD]
profondeur: [rapide/approfondie/exhaustive]
sources: [nombre]
---

[Contenu complet du rapport]

Mettre à jour memory/knowledge/market-insights.md avec un résumé :
## Veille [sujet] - [date]
- Points clés : [3 bullets]
- Tendances : [liste courte]
- Opportunités : [liste courte]
```

### Étape 5 : Actions suivantes

```
"Veille terminée ! [X] sources scannées.

Que veux-tu faire avec ces insights ?

a) Écrire un post LinkedIn sur un angle identifié -> /post
b) Planifier du contenu autour des tendances -> /content-plan
c) Créer un carrousel résumant les findings -> /carousel
d) Analyser un concurrent repéré -> /audit
e) Approfondir une entreprise spécifique -> /research
f) Prospecter dans ce marché -> /prospect
g) Écrire un texte publicitaire basé sur les insights -> /ad-copy
h) Refaire une veille plus approfondie sur un sous-sujet -> /veille
i) Sauvegarder et c'est tout"
```

## Règles

- TOUJOURS commencer par WebSearch pour le contexte général avant de scanner les sources spécifiques
- TOUJOURS paralléliser les recherches multi-sources quand possible
- TOUJOURS synthétiser en 3 points clés maximum avant le rapport détaillé
- TOUJOURS contextualiser par rapport à l'ICP et l'offre si configurés
- TOUJOURS proposer des opportunités actionnables (pas juste de l'information)
- TOUJOURS sauvegarder dans memory/knowledge/veille/
- NE PAS inventer d'informations - citer les sources pour chaque élément
- NE PAS inclure de sections vides - omettre les sources sans résultat
- Limites de recherches par profondeur :
  - Rapide : max 8 WebSearch + 2 WebFetch
  - Approfondie : max 15 WebSearch + 5 WebFetch
  - Exhaustive : max 25 WebSearch + 10 WebFetch
- En cas d'erreur LinkedIn, close_session et retenter UNE fois
- Indiquer clairement la date des informations trouvées (fraîcheur des données)
- Identifier les signaux faibles (éléments émergents mentionnés dans 1-2 sources seulement)
- Adapter les sources au sujet (pas de GitHub/HN pour un sujet non-tech)
