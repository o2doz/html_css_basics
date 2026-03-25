# 0.2 Révisions HTML & CSS - CV en ligne

## Objectif

Créer une page web simple représentant un **CV en ligne** en utilisant HTML et CSS.

> **Important** : Remplacez les informations de Jean Dupont par **vos propres informations** (nom, prénom, formation, compétences, etc.).

## Instructions

### 1. Structure HTML (`index.html`)

Créez un fichier `index.html` contenant les éléments suivants :

- La **structure de base** d'une page HTML (`<!DOCTYPE html>`, `<html>`, `<head>`, `<body>`)
- Un lien vers le fichier `style.css` dans le `<head>`
- Un **titre principal** `<h1>` avec votre nom et prénom
- Un **sous-titre** `<h2>` avec votre formation (ex: "Étudiant en BTS SIO")
- Plusieurs **sections** avec des titres `<h2>` pour :
  - **Formation** : listez vos diplômes et formations dans une liste `<ul>`
  - **Compétences** : créez plusieurs `<div>` côte à côte (une par compétence) à l'intérieur d'un conteneur `<div class="competences">`. Chaque `<div>` aura la classe `competence`
  - **Expériences** : décrivez vos expériences (stage, job, etc.) avec des paragraphes `<p>`
  - **Contact** : ajoutez un lien `<a>` vers une adresse email et un paragraphe avec votre ville

### 2. Mise en forme CSS (`style.css`)

Créez un fichier `style.css` pour mettre en forme votre CV :

- Changez la **police** du `body` (par exemple : `Arial, sans-serif`)
- Ajoutez une **couleur de fond** au `body`
- Centrez le contenu et limitez sa **largeur maximale**
- Donnez une **couleur** aux titres `<h1>` et `<h2>`
- Ajoutez un **fond blanc** et une **ombre** au conteneur principal
- Changez la **couleur des liens** au survol (`:hover`)
- Utilisez **Flexbox** sur le conteneur `.competences` pour afficher les compétences **côte à côte** :
  - `display: flex` pour activer Flexbox
  - `flex-wrap: wrap` pour que les éléments passent à la ligne si besoin
  - `gap` pour ajouter un espace entre chaque compétence
- Donnez un **style de carte** à chaque `.competence` (fond coloré, padding, bords arrondis)

### 3. Rendu attendu

Une page web simple et lisible qui présente votre CV avec :
- Un en-tête avec votre nom et votre titre
- Des sections clairement séparées
- Les compétences affichées **côte à côte** grâce à Flexbox
- Une mise en forme propre et agréable

## Fichiers fournis

| Fichier       | Description                        |
|---------------|------------------------------------|
| `index.html`  | Structure HTML du CV               |
| `style.css`   | Mise en forme CSS du CV            |

## Rappels

- Pour ouvrir votre page, double-cliquez sur le fichier `index.html` ou utilisez l'extension **Live Server** dans VS Code.
- Le CSS se lie au HTML grâce à la balise `<link>` dans le `<head>` :
  ```html
  <link rel="stylesheet" href="style.css">
  ```
- Les **balises HTML** fonctionnent par paires : `<h1>Texte</h1>`
- Le CSS cible des éléments avec des **sélecteurs** : `h1 { color: blue; }`
- **Flexbox** permet d'aligner des éléments côte à côte :
  ```css
  .conteneur {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
  }
  ```
