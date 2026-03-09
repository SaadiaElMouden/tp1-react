# TP1 - Initiation à React 

Projet réalisé dans le cadre d'un travail pratique d'introduction à **React**. Il couvre les bases fondamentales de la bibliothèque : création de composants, utilisation des props, validation avec PropTypes et rendu de listes.

---

##  Description

Cette application React présente plusieurs composants indépendants et réutilisables, chacun illustrant un concept clé de React :

| Composant | Rôle |
|---|---|
| `HelloWorld` | Affiche un message de bienvenue statique |
| `Greeting` | Salutation personnalisée via une prop `prenom` |
| `Profil` | Affiche le nom et la photo d'un utilisateur |
| `Voiture` | Affiche les informations d'un véhicule (marque, modèle, couleur) |
| `ListeCourses` | Rendu dynamique d'une liste d'éléments |

---



## 🛠️ Technologies utilisées

- [React](https://react.dev/) `^18`
- [Create React App](https://create-react-app.dev/)
- [PropTypes](https://www.npmjs.com/package/prop-types)
- JavaScript (ES6+)
- CSS

---

## 📁 Structure du projet

![strecture de projet](screens/strecteure_projet.jpeg)

---

##  Création d'un nouveau projet React
on crée un nouveau projet et on l'ouvre via les commandes 
npx create-react-app tp-react
cd tp-react
npm start
![création de projet](screens/Start_projet.jpeg)

## composant HelloWorld 
on crée le composant HelloWorld aprés en l'utilise dans App.js et on trouve le resultat suivant dans le navigature
![HelloWord](screens/HelloWorld.jpeg)

## Composant Greeting

on crée le Composant Greeting aprés en l'utilise dans App.js et on trouve le resultat suivant dans le navigature
![Greeting](screens/Greeting.jpeg)

## Création du composant Profil.js avec PropTypes
on a installer les PropTypes via la commande npm install prop-types
aprés on a crée le composant Profil.js avec PropTypes et l'integre en App.js et en trouve le resultat suivant dans le navigateur 

![Profi](screens/Profi.jpeg)

## Création d’un composant « Voiture » avec props
 on a crée le composant voiture avec les PropTypes et on a l'ajouté en App.js et on trouve le resultat suivant dans le navigateur

![Voiture](screens/Voiture.jpeg)
## Composant de liste dynamique « ListeCourses »

on a crée le composant ListeCourses avec les PropTypes et on a l'ajouté en App.js et on a affiché deux listes differentes  et on trouve le resultat suivant dans le navigateur

![ListeCourses](screens/ListeCourses.jpeg)