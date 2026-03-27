---
name: meta-ads-setup
description: Guide pas a pas pour connecter Meta Ads (Facebook/Instagram) au GTM Growth Brain. Verification du MCP, configuration Pipeboard, premier test.
trigger_keywords:
  - meta ads setup
  - connecter meta
  - configurer meta ads
  - facebook ads setup
  - instagram ads setup
  - meta ads
related_skills:
  - onboarding
  - meta-campaign
  - meta-targeting
  - meta-perf
---

# Meta Ads Setup

Guide de connexion et configuration de Meta Ads (Facebook/Instagram).

## Quand activer

- L'utilisateur tape `/meta-ads-setup`
- L'utilisateur veut connecter Meta Ads pour la premiere fois

## Workflow

### Etape 1 : Verifier le MCP

```
Tester un appel Meta Ads (ex: lister les campagnes ou infos compte).

Si OK -> "Meta Ads est connecte ! Je vois ton compte."
Si erreur -> Passer a l'etape 2
```

### Etape 2 : Guide de configuration

```
"Pour connecter Meta Ads, tu as besoin de 3 choses :

1. COMPTE META BUSINESS
   -> Va sur https://business.facebook.com
   -> Assure-toi d'avoir un compte Business Manager
   -> Note ton Ad Account ID (format : act_XXXXXXXXX)

2. TOKEN D'ACCES META
   -> Va sur https://developers.facebook.com/tools/explorer/
   -> Genere un token avec les permissions :
     - ads_read
     - ads_management
     - business_management
   -> Pour un token longue duree :
     Echange le token court via l'API Graph
     (un token court expire en 1h, un long en 60 jours)

3. CLE API PIPEBOARD
   -> Va sur https://pipeboard.co
   -> Cree un compte (gratuit pour commencer)
   -> Connecte ton compte Meta
   -> Copie ta cle API Pipeboard

Tu as tout ca ? Donne-moi les infos et je configure."
```

### Etape 3 : Configurer

Mettre a jour `memory/operational/ads-config.md` section Meta Ads :

```markdown
## Meta Ads
- Ad Account ID : [act_XXXXXXXXX]
- Pipeboard : Configure
- Statut : Connecte
- Date de connexion : [date]
- Pages Facebook : [liste des pages]
- Pixel ID : [si installe]
```

### Etape 4 : Tester la connexion

```
1. Lister les campagnes existantes
   -> Verifier que le compte est accessible

2. Verifier les pages Facebook associees
   -> Necessaire pour creer des publicites

3. Verifier le Pixel (si installe)
   -> Necessaire pour le tracking des conversions

4. Afficher le resultat :
   "Connexion reussie !

   Compte : [nom du compte]
   Ad Account ID : [id]
   Pages Facebook : [nombre]
   Pixel : [installe/pas installe]
   Campagnes actives : [nombre]
   Depense 7 derniers jours : [montant] EUR

   Tu es pret a utiliser Meta Ads !"
```

### Etape 5 : Verifier le Pixel (optionnel)

```
"Le Pixel Meta est essentiel pour tracker les conversions.

As-tu un Pixel installe sur ton site ?
a) Oui, il est installe
b) Non, je n'en ai pas
c) Je ne sais pas

Si non/ne sais pas :
'Je te recommande d'installer le Pixel Meta avant de lancer des campagnes.
Voici comment faire :
1. Va dans Events Manager (https://business.facebook.com/events_manager)
2. Cree un nouveau Pixel
3. Installe le code sur ton site (dans le <head>)
4. Verifie avec l'extension Chrome 'Meta Pixel Helper'

Sans Pixel, tu peux quand meme lancer des campagnes pour du trafic,
mais tu ne pourras pas mesurer les conversions.'"
```

### Etape 6 : Prochaines etapes

```
"Meta Ads est connecte !

Tu peux maintenant :
- /meta-campaign : creer ta premiere campagne Facebook/Instagram
- /meta-targeting : definir tes audiences
- /meta-perf : voir les performances de tes campagnes
- /brief : definir ton identite visuelle pour les publicites"
```

## Regles

- TOUJOURS guider pas a pas
- NE JAMAIS stocker les tokens dans un fichier visible
- Les credentials doivent etre dans .mcp.json ou via Pipeboard
- TOUJOURS tester la connexion apres configuration
- TOUJOURS verifier si le Pixel est installe
- Les budgets Meta sont en centimes (multiplier par 100 pour envoyer)
- Rappeler que les tokens Meta expirent (60 jours max)
