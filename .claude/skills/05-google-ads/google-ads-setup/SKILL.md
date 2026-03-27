---
name: google-ads-setup
description: Guide pas a pas pour connecter Google Ads au GTM Growth Brain. Verification du MCP, configuration des credentials, premier test.
trigger_keywords:
  - google ads setup
  - connecter google ads
  - configurer google ads
  - google ads
  - setup google
related_skills:
  - onboarding
  - google-campaign
  - google-keywords
  - google-perf
---

# Google Ads Setup

Guide de connexion et configuration de Google Ads.

## Quand activer

- L'utilisateur tape `/google-ads-setup`
- L'utilisateur veut connecter Google Ads pour la premiere fois

## Workflow

### Etape 1 : Verifier le MCP

```
Tester : mcp__google-ads__list_accounts()

Si OK -> "Google Ads est connecte ! Je vois [X] compte(s)."
Si erreur -> Passer a l'etape 2
```

### Etape 2 : Guide de configuration

```
"Pour connecter Google Ads, tu as besoin de 5 choses :

1. DEVELOPER TOKEN
   -> Va sur https://ads.google.com/aw/apicenter
   -> Copie ton Developer Token
   -> Si tu n'en as pas, demande l'acces (peut prendre quelques jours)

2. CLIENT ID (OAuth2)
   -> Va sur https://console.cloud.google.com
   -> Cree un projet ou utilise un existant
   -> Active l'API Google Ads
   -> Cree des identifiants OAuth2 (type 'Application de bureau')
   -> Copie le Client ID

3. CLIENT SECRET
   -> Dans la meme page que le Client ID
   -> Copie le Client Secret

4. REFRESH TOKEN
   -> Utilise l'outil OAuth Playground de Google
   -> Ou genere-le via le script d'authentification du MCP
   -> C'est le token qui permet de se connecter sans re-authentifier

5. LOGIN CUSTOMER ID
   -> C'est le numero de ton compte Google Ads (sans tirets)
   -> Format : XXXXXXXXXX (10 chiffres)
   -> Si tu as un compte manager (MCC), c'est le numero du MCC

Tu as tout ca ? Donne-moi les infos et je configure."
```

### Etape 3 : Configurer

Mettre a jour `memory/operational/ads-config.md` section Google Ads :

```markdown
## Google Ads
- Customer ID : [id]
- Developer Token : [configure dans .mcp.json]
- Statut : Connecte
- Date de connexion : [date]
```

### Etape 4 : Tester la connexion

```
1. mcp__google-ads__list_accounts()
   -> Verifier que le compte apparait

2. mcp__google-ads__get_campaign_performance(customer_id=id, date_range="LAST_7_DAYS")
   -> Verifier les permissions

3. Afficher le resultat :
   "Connexion reussie !

   Compte : [nom du compte]
   ID : [customer_id]
   Campagnes actives : [nombre]
   Depense 7 derniers jours : [montant] EUR

   Tu es pret a utiliser Google Ads !"
```

### Etape 5 : Prochaines etapes

```
"Google Ads est connecte !

Tu peux maintenant :
- /google-keywords : rechercher des mots-cles
- /google-campaign : creer ta premiere campagne
- /google-perf : voir les performances de tes campagnes"
```

## Regles

- TOUJOURS guider pas a pas (l'utilisateur est peut-etre debutant)
- NE JAMAIS stocker les credentials dans un fichier visible (config.md)
- Les credentials doivent etre dans .mcp.json via des variables d'environnement
- TOUJOURS tester la connexion apres configuration
- Si le developer token est en mode test, prevenir que les campagnes ne seront pas diffusees
