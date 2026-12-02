# Questionnaire de début de projet

Questionnaire interactif à transmettre au client en début de projet : 8 sections, 47 questions, charte graphique Geoffrey Royer.

## Fonctionnement

- Navigation section par section avec barre de progression
- Boutons de réponse rapide (Oui / Non / Je ne sais pas) et champ de précisions
- Sauvegarde automatique dans le navigateur du client (localStorage)
- Récapitulatif final avec export CSV (compatible Excel), copie du texte et impression / PDF

Aucune réponse n'est envoyée à un serveur : le client télécharge son fichier et le renvoie par e-mail.

## Mise en ligne avec GitHub Pages

1. Ouvrir Settings > Pages
2. Source : Deploy from a branch
3. Branche : main, dossier : / (root), puis Save
4. Le questionnaire est disponible sur https://georoy44.github.io/questionnaire-debut-projet/

## Modifier les questions

Les sections et questions se trouvent dans le tableau `S` du fichier `index.html`. Le chiffre en fin de ligne définit le type de réponse : 0 = texte libre, 1 = Oui / Non / Je ne sais pas + précisions, 2 = Tutoiement / Vouvoiement / Les deux.
