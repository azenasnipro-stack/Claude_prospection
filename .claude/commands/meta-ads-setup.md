---
description: Guide pas à pas pour connecter Meta Ads (Facebook/Instagram) à Claude Growth OS. Vérification du MCP, configuration Pipeboard, premier test.
---
# Meta Ads Setup

Guide de connexion et configuration de Meta Ads (Facebook/Instagram).

## Quand activer

- L'utilisateur tape `/meta-ads-setup`
- L'utilisateur veut connecter Meta Ads pour la première fois

## Workflow

### Étape 1 : Vérifier le MCP

```
Tester un appel Meta Ads (ex: lister les campagnes ou infos compte).

Si OK -> "Meta Ads est connecté ! Je vois ton compte."
Si erreur -> Passer à l'étape 2
```

### Étape 2 : Guide de configuration

```
"Pour connecter Meta Ads, tu as besoin de 3 choses :

1. COMPTE META BUSINESS
   -> Va sur https://business.facebook.com
   -> Assure-toi d'avoir un compte Business Manager
   -> Note ton Ad Account ID (format : act_XXXXXXXXX)

2. TOKEN D'ACCES META
   -> Va sur https://developers.facebook.com/tools/explorer/
   -> Génère un token avec les permissions :
     - ads_read
     - ads_management
     - business_management
   -> Pour un token longue durée :
     Échange le token court via l'API Graph
     (un token court expire en 1h, un long en 60 jours)

3. CLE API PIPEBOARD
   -> Va sur https://pipeboard.co
   -> Crée un compte (gratuit pour commencer)
   -> Connecte ton compte Meta
   -> Copie ta clé API Pipeboard

Tu as tout ça ? Donne-moi les infos et je configure."
```

### Étape 3 : Configurer

Mettre à jour `memory/operational/ads-config.md` section Meta Ads :

```markdown
## Meta Ads
- Ad Account ID : [act_XXXXXXXXX]
- Pipeboard : Configuré
- Statut : Connecté
- Date de connexion : [date]
- Pages Facebook : [liste des pages]
- Pixel ID : [si installé]
```

### Étape 4 : Tester la connexion

```
1. Lister les campagnes existantes
   -> Vérifier que le compte est accessible

2. Vérifier les pages Facebook associées
   -> Nécessaire pour créer des publicités

3. Vérifier le Pixel (si installé)
   -> Nécessaire pour le tracking des conversions

4. Afficher le résultat :
   "Connexion réussie !

   Compte : [nom du compte]
   Ad Account ID : [id]
   Pages Facebook : [nombre]
   Pixel : [installé/pas installé]
   Campagnes actives : [nombre]
   Dépense 7 derniers jours : [montant] EUR

   Tu es prêt à utiliser Meta Ads !"
```

### Étape 5 : Vérifier le Pixel (optionnel)

```
"Le Pixel Meta est essentiel pour tracker les conversions.

As-tu un Pixel installé sur ton site ?
a) Oui, il est installé
b) Non, je n'en ai pas
c) Je ne sais pas

Si non/ne sais pas :
'Je te recommande d'installer le Pixel Meta avant de lancer des campagnes.
Voici comment faire :
1. Va dans Events Manager (https://business.facebook.com/events_manager)
2. Crée un nouveau Pixel
3. Installe le code sur ton site (dans le <head>)
4. Vérifie avec l'extension Chrome 'Meta Pixel Helper'

Sans Pixel, tu peux quand même lancer des campagnes pour du trafic,
mais tu ne pourras pas mesurer les conversions.'"
```

### Étape 6 : Prochaines étapes

```
"Meta Ads est connecté !

Tu peux maintenant :
- /meta-campaign : créer ta première campagne Facebook/Instagram
- /meta-targeting : définir tes audiences
- /meta-perf : voir les performances de tes campagnes
- /brief : définir ton identité visuelle pour les publicités"
```

## Règles

- TOUJOURS guider pas à pas
- NE JAMAIS stocker les tokens dans un fichier visible
- Les credentials doivent être dans .mcp.json ou via Pipeboard
- TOUJOURS tester la connexion après configuration
- TOUJOURS vérifier si le Pixel est installé
- Les budgets Meta sont en centimes (multiplier par 100 pour envoyer)
- Rappeler que les tokens Meta expirent (60 jours max)
