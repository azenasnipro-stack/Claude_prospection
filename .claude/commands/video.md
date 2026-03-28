---
description: Generer une video publicitaire via OpenRouter (Veo 3.1). Prompt enrichi avec le brief creatif, sauvegarde locale et Airtable.
---
# Video Generate - Generateur de videos publicitaires

Genere une video publicitaire courte via OpenRouter (Veo 3.1, alpha).

## Quand activer

- L'utilisateur tape `/video`
- L'utilisateur demande de generer/creer une video publicitaire

## Pre-requis

```
1. Lire memory/identity/brand.md -> couleurs, style, ton
   Si vide ou "[A CONFIGURER]" -> "Lance /brief d'abord pour definir ton identite visuelle."

2. Lire memory/operational/config.md -> Base ID Airtable, Table Visuels ID

3. Verifier OPENROUTER_API_KEY : echo $OPENROUTER_API_KEY
   Si vide -> "Configure ta cle API : export OPENROUTER_API_KEY='ta-cle' (https://openrouter.ai/keys)"
```

## Workflow

### Etape 1 : Choix du concept

```
"Quel type de video tu veux generer ?

a) Publicite produit/service (courte, percutante)
b) Teaser pour un post LinkedIn ou une campagne
c) Story/Reel Instagram
d) Autre (decris ce que tu veux)

Donne-moi une description en quelques phrases de ce que tu imagines."
```

### Etape 2 : Enrichissement du prompt

TOUJOURS enrichir le prompt utilisateur avec le brief creatif (brand.md).

```
Prompt enrichi = prompt utilisateur + enrichissement automatique

Enrichissement a ajouter :
- Style : "{style} cinematography"
- Ton : "{ton} mood"
- Couleurs : "featuring {couleurs} color palette"
- Qualite : "professional commercial quality, cinematic lighting"
- Duree : "short video clip, 5-10 seconds"
- Elements obligatoires depuis brand.md

Exemple :
- User : "une personne qui decouvre notre outil sur son ecran et sourit"
- Brief : ton=professionnel, style=moderne, couleurs=bleu
- Enrichi : "a professional person discovering a software tool on their screen and smiling with satisfaction,
  modern cinematography, blue color accents, warm lighting, professional commercial quality,
  cinematic, short video clip 5-10 seconds"
```

Montrer le prompt enrichi :
```
"Voici le prompt que je vais envoyer :

---
[prompt enrichi]
---

Modele : Veo 3.1 (alpha)
Note : La generation video est en alpha. Le resultat peut varier.

On genere ? (oui / modifier)"
```

### Etape 3 : Generation

```
1. Appeler OpenRouter :
   curl -X POST "https://openrouter.ai/api/v1/chat/completions" \
     -H "Authorization: Bearer $OPENROUTER_API_KEY" \
     -H "Content-Type: application/json" \
     -d '{
       "model": "google/veo-3.1",
       "messages": [{"role": "user", "content": "[prompt enrichi]"}],
       "modalities": ["video", "text"]
     }'

2. Extraire la video de la reponse

3. Sauvegarder localement :
   - Dossier : generated/videos/
   - Nom : veo31_{timestamp}.mp4

4. Sauvegarder dans Airtable (table Visuels) :
   mcp__airtable__create_record(
     baseId, tableId,
     fields: {
       "Nom": "veo31_{date}",
       "Type": "Video",
       "Prompt": prompt_enrichi,
       "Format": format_choisi,
       "Statut": "Genere",
       "Date creation": date_jour
     }
   )
```

### Etape 4 : Apercu et decision

```
"Video generee !

Fichier : generated/videos/[nom].mp4

Qu'est-ce que tu veux faire ?
a) Valider (statut -> Valide)
b) Rejeter et regenerer (meme prompt)
c) Modifier le prompt et regenerer
d) Utiliser dans une campagne Meta (/meta-campaign)
e) Generer un visuel statique du meme concept (/visuel)"
```

## Regles

- TOUJOURS enrichir le prompt avec le brief creatif (brand.md)
- TOUJOURS prevenir que la generation video est en alpha
- TOUJOURS sauvegarder localement dans generated/videos/ ET dans Airtable
- TOUJOURS montrer le chemin du fichier apres generation
- NE PAS generer sans confirmation de l'utilisateur
- NE PAS promettre de resultat precis (alpha = qualite variable)
- Utiliser les valeurs EXACTES des singleSelect d'Airtable (Type: "Video")
