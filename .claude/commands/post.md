---
description: Écrire des posts LinkedIn optimisés avec hooks percutants, storytelling, et CTA stratégique. Adapte au ton et au positionnement de l'utilisateur.
---
# Post LinkedIn

Écrire des posts LinkedIn optimisés pour l'engagement.

## Quand activer

- L'utilisateur tape `/post`
- L'utilisateur demande d'écrire un post LinkedIn

## Prérequis

```
1. Lire memory/identity/persona.md -> ton, nom, entreprise
2. Lire memory/identity/offer.md -> positionnement (si défini)
3. Lire memory/identity/persona.md (section Client Ideal) -> audience cible
```

## Workflow

### Étape 1 : Définir le sujet

```
"Sur quoi tu veux écrire ?

a) J'ai un sujet précis : [décris]
b) Inspire-moi ! (je te propose des idées basées sur ton positionnement)
c) Je veux reagir a une actualite / tendance
d) Je veux partager un apprentissage / une leçon
e) Je veux promouvoir mon offre (soft sell)"
```

**Si b)** : Proposer 5 idées basées sur les piliers de valeur (offer.md) et l'ICP.

### Étape 2 : Choisir le format

```
"Quel format pour ce post ?

a) Story (recit personnel + leçon) - Engagement fort
b) Liste (X conseils/erreurs/astuces) - Partage eleve
c) Contrarian (opinion contre-intuitive) - Debat
d) How-to (tutoriel etape par etape) - Valeur
e) Avant/Apres (transformation) - Preuve sociale
f) Question (sondage/debat) - Commentaires"
```

### Étape 3 : Générer le post

**Structure obligatoire :**

```
HOOK (2-3 premières lignes) :
- Doit ARRETER le scroll
- Pas de "Aujourd'hui je vais vous parler de..."
- Techniques : chiffre choc, question, contradiction, confession

CORPS (5-15 lignes) :
- Une idée par paragraphe
- Phrases courtes (max 15 mots)
- Espacement : sauter une ligne entre chaque paragraphe
- Utiliser des listes si format liste

CONCLUSION + CTA (2-3 lignes) :
- Resumer la leçon
- CTA : question ouverte, partage, lien (1 seul)
```

**Exemple de génération :**
```
"Voici ton post :

---
[HOOK]

[CORPS]

[CTA]

---

Longueur : ~[X] mots / ~[X] caractères
Format : [story/liste/contrarian/how-to/avant-apres/question]

Tu veux :
a) Publier tel quel
b) Modifier le hook
c) Raccourcir / allonger
d) Changer le ton
e) Générer une variante differente"
```

### Étape 4 : Optimiser

Vérifier les règles d'optimisation LinkedIn :
- Hook dans les 2 premières lignes (avant le "voir plus")
- Pas de lien dans le post (mettre en commentaire)
- Hashtags : 3-5 max, pertinents, en fin de post
- Meilleur moment de publication : mardi-jeudi, 8h-10h ou 17h-18h
- Pas d'emojis excessifs

### Étape 5 : Stocker (optionnel)

Si l'utilisateur veut sauvegarder dans le CRM :
```
mcp__airtable__create_record(
  baseId, tableId=contenu_table_id,
  fields: {
    "Titre": titre_court,
    "Type": "Post LinkedIn",
    "Statut": "Brouillon",
    "Contenu": texte_complet,
    "Plateforme": "LinkedIn",
    "Date publication": date_prevue
  }
)
```

## Règles de style

### HOOKS qui marchent
- "J'ai perdu [X] en faisant [Y]."
- "[Chiffre choc] et pourtant [contradiction]."
- "Arrete de [croyance commune]."
- "La verite sur [sujet] que personne ne dit."
- "Il y a 6 mois, j'etais [situation]. Aujourd'hui, [résultat]."

### À ÉVITER
- "Bonjour a tous !" / "Chers collegues"
- Paragraphes de plus de 3 lignes
- Plus de 1 CTA par post
- Liens dans le corps du post (commentaire)
- Posts purement promotionnels (ratio 80% valeur / 20% promo)
- Jargon technique incomprehensible pour l'ICP

### TON
- Respecter le ton de persona.md
- Écrire comme on parle (pas comme un communique de presse)
- Authenticite > perfection
