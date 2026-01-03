TODO: Un guide de démarrage utilisateur, illustrant les principales fonctions du logiciel

# _**SRU-TOOL**_

Ce guide de démarrage a pour objectif de présenter **_SRU-Tool_** et d’accompagner un utilisateur dans sa prise en main rapide du logiciel. SRU-Tool est un outil en ligne de commande destiné à consulter, exploiter et vérifier des données d’emplois du temps et d’occupation de salles de classe à partir de fichiers au format .cru. 
Ce guide s’adresse notamment :

* aux étudiants et enseignants souhaitant consulter des salles, des créneaux ou générer leur agenda,

* aux gestionnaires ou responsables administratifs désirant analyser l’occupation des salles, vérifier la cohérence des données ou obtenir des synthèses.

Il décrit les principales fonctionnalités du logiciel du point de vue utilisateur, ainsi que les commandes nécessaires pour les utiliser.
Les aspects techniques internes sont plutôt abordés et détaillés dans le Guide développeur.

## 
## 1. Présentation de SRU-Tool

SRU-Tool est un utilitaire en ligne de commande (CLI) développé en Node.js.
Il permet d’exploiter des fichiers d’emplois du temps au format .cru afin d’obtenir rapidement des informations utiles concernant l’utilisation des salles et les créneaux de cours.

Le logiciel repose sur une utilisation simple via le terminal et fournit :

* des résultats textuels directement affichés à l’écran ;

* des fichiers de sortie (CSV, graphiques, calendriers) selon les options utilisées.

##
## 2. Prérequis

Avant d’utiliser SRU-Tool, l’utilisateur doit disposer de :

* Node.js (version 16 ou supérieure),

* un terminal (Linux, macOS ou Windows),

* un fichier de données au format .cru.

L’outil Git est recommandé pour cloner le dépôt, mais reste optionnel.

##
## 3. Installation

Pour une première utilisation, les étapes suivantes sont nécessaires :

* Cloner le dépôt du projet : _ git clone <url_du_depot>_

* Se placer dans le répertoire du projet : _cd sru-tool_

* Installer les dépendances : _npm install_

Une fois ces étapes terminées, SRU-Tool est prêt à être utilisé.
