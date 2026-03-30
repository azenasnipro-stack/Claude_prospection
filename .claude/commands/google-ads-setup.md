---
description: Guide pas à pas pour connecter Google Ads à Claude Growth OS. Vérification du MCP, configuration des credentials, premier test.
---
# Google Ads Setup

Guide de connexion et configuration de Google Ads.

## Quand activer

- L'utilisateur tape `/google-ads-setup`
- L'utilisateur veut connecter Google Ads pour la première fois

## Workflow

### Étape 1 : Vérifier le MCP

```
Tester : mcp__google-ads__list_accounts()

Si OK -> "Google Ads est connecté ! Je vois [X] compte(s)."
Si erreur -> Passer a l'etape 2
```

### Étape 2 : Guide de configuration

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
   -> Dans la même page que le Client ID
   -> Copie le Client Secret

4. REFRESH TOKEN
   -> Utilise l'outil OAuth Playground de Google
   -> Ou généré-le via le script d'authentification du MCP
   -> C'est le token qui permet de se connecter sans re-authentifier

5. LOGIN CUSTOMER ID
   -> C'est le numéro de ton compte Google Ads (sans tirets)
   -> Format : XXXXXXXXXX (10 chiffres)
   -> Si tu as un compte manager (MCC), c'est le numéro du MCC

Tu as tout ça ? Donne-moi les infos et je configure."
```

### Étape 3 : Configurer

Mettre a jour `memory/operational/ads-config.md` section Google Ads :

```markdown
## Google Ads
- Customer ID : [id]
- Developer Token : [configure dans .mcp.json]
- Statut : Connecte
- Date de connexion : [date]
```

### Étape 4 : Tester la connexion

```
1. mcp__google-ads__list_accounts()
   -> Vérifier que le compte apparait

2. mcp__google-ads__get_campaign_performance(customer_id=id, date_range="LAST_7_DAYS")
   -> Vérifier les permissions

3. Afficher le résultat :
   "Connexion reussie !

   Compte : [nom du compte]
   ID : [customer_id]
   Campagnes actives : [nombre]
   Dépense 7 derniers jours : [montant] EUR

   Tu es prêt a utiliser Google Ads !"
```

### Étape 5 : Prochaines étapes

```
"Google Ads est connecté !

Tu peux maintenant :
- /google-keywords : rechercher des mots-clés
- /google-campaign : créer ta première campagne
- /google-perf : voir les performances de tes campagnes"
```

## Règles

- TOUJOURS guider pas a pas (l'utilisateur est peut-etre debutant)
- NE JAMAIS stocker les credentials dans un fichier visible (config.md)
- Les credentials doivent etre dans .mcp.json via des variables d'environnement
- TOUJOURS tester la connexion apres configuration
- Si le developer token est en mode test, prevenir que les campagnes ne seront pas diffusees
