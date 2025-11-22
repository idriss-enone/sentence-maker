# Sentence Maker — Projet JavaScript

Ce projet est un petit programme JavaScript qui génère automatiquement deux histoires différentes à partir d’un **template de phrase**.
Il permet de s’exercer à la manipulation de **variables**, à la **réassignation**, à la **construction de chaînes de caractères**, et à l’utilisation de `console.log()`.

L’objectif est de comprendre comment assembler dynamiquement une phrase en combinant plusieurs éléments textuels.

--- 

## Description du projet

Le projet **Sentece Maker** repose sur un système de variables représentant différents éléments d’une phrase : adjectifs, noms, lieu, verbe…

Ces variables sont ensuite insérées dans un **modèle d’histoire prédéfini**, afin de générer automatiquement deux récits :

1. Un premier récit créé avec une première série de mots ;

2. Un second récit créé après réassignation des variables, en utilisant le même template.

Ce projet introduit des concepts fondamentaux en JavaScript :

- déclaration de variables avec **let**,
- assignation et **réassignation** de valeurs,
- création de **strings** et utilisation de modèles textuels,
- **concaténation** ou insertion de variables dans une phrase,
- affichage dans la console avec console.log().



Ce programme a été conçu pour mettre en pratique plusieurs notions fondamentales :

- déclaration de variables avec **let**,
- gestion de la **réassignation**,
- utilisation de **variables dans des strings**,
- manipulation de `console.log()`,
- organisation simple d’un script JavaScript.

---

## Objectifs du projet

- Déclarer les variables suivantes :
`adjective`, `noun`, `verb`, `place`, `adjective2`, `noun2`
- Leur assigner des valeurs textuelles.
- Créer la variable `firstStory`.
- Générer une première histoire avec ce template
  > "Once upon a time, there was a(n) [adjective] [noun] who loved to eat [noun2].  
  > The [noun] lived in a [place] and had [adjective2] nostrils that blew fire when it was [verb]."
- Afficher la première histoire dans la console avec le message :
  **"First story: [firstStory]"**
- Réassigner de nouvelles valeurs aux variables.
- Créer `secondStory` à partir du même template.
- Afficher la seconde histoire avec :
  **"Second story: [secondStory]"**

---

## Aperçu du résultat

Voici un exemple de ce que le programme peut afficher dans la console :
![Aperçu du projet](demo.PNG)

---

## Compétences acquises

- Manipulation des **variables** en JavaScript..
- Réassignation de valeurs avec `let`.
- Construction dynamique de phrases à partir d’un template.
- Manipulation de **strings** et de la concaténation.
- Utilisation de `console.log()` pour afficher des résultats..
- Compréhension de la logique séquentielle d’un script simple.
- Rédaction de **commentaires** utiles pour documenter le code.

---

## Technologies utilisées

| Technologie | Description |
|--------------|-------------|
| **JavaScript (ES6+)** | Langage dans lequel les histoires sont générées |
| **Console du navigateur / Node.js** | Environnement d’exécution du script |
| **VS Code** | Éditeur de code recommandé |

---

##  Lancer le projet

1. **Cloner le dépôt GitHub :**
   ```bash
   git clone https://github.com/idriss-enone/sentence-maker.git 

2. **Ouvrir le projet :**

  - Ouvrir le dossier dans **VS Code**.
  - Ouvrir le fichier `script.js`.

3. **Exécuter le code :**
    - Via la console du navigateur dans une page HTML liée au script ;
    - Ou via Node.js :
      ```bash
      node script.js