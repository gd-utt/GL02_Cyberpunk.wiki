TODO: Un guide destiné aux développeurs qui auront à maintenir le code décrivant l’organisation du programme ainsi que ses pistes d’évolution à moyen terme.

# _**SRU-TOOL**_

Ce guide s’adresse aux développeurs amenés à maintenir, corriger ou faire évoluer le projet SRU-Tool. Il décrit :

* l’organisation générale du projet,

* l’architecture du programme,

* le rôle des principaux fichiers,

* les mécanismes de traitement des données,

* ainsi que des pistes d’évolution à moyen terme.

L’utilisation du logiciel du point de vue utilisateur est décrite dans le Guide de démarrage.

##
## 1. Pré-requis et environnement de développement

Environnement requis : 
* Node.js version 16 ou supérieure
* Un terminal compatible (Linux, macOS, Windows)
* npm (fourni avec Node.js)

Mise en place du projet : _npm install_. Cette commande installe les dépendances listées dans package.json.

##
## 2. Organisation générale du projet

L’arborescence principale du projet est la suivante : 
.

├── node_modules/

├── tests/

├── sample.cru

├── sru-tool.js

├── package.json

├── package-lock.json

├── README.md

├── LICENSE.md

└── eslintrc.json


### Description des éléments principaux

* sru-tool.js : Point d’entrée principal du programme.
Il contient la logique de parsing des arguments CLI, le chargement du fichier .cru et l’exécution des fonctionnalités demandées.
* sample.cru :
Fichier d’exemple utilisé pour tester le programme et illustrer le format des données.
* tests/ :
Dossier contenant les tests du projet, notamment liés à la génération des fichiers iCalendar.
* package.json : 
Déclare les dépendances du projet, les scripts et les métadonnées.
* node_modules/ : 
Contient les dépendances installées via npm (non modifié manuellement).

##
## 3. Dépendances principales

Le projet repose sur les dépendances suivantes :

* fs (module natif Node.js) : 
Utilisé pour la lecture du fichier .cru et l’écriture des fichiers de sortie (CSV, PNG, ICS).

* commander:
Permet de définir et analyser les options de ligne de commande (--cours, --salle, etc.).

* vega / vega-lite:
Utilisées pour la génération des graphiques synthétiques d’occupation des salles.

Ces dépendances sont déclarées dans package.json.

##
## 4. Fonctionnement général du programme

Le déroulement global de SRU-Tool est le suivant :

* Analyse des arguments passés en ligne de commande (commander)

* Lecture du fichier .cru (fs)

* Parsing du contenu du fichier :

1. identification des matières

2. extraction des créneaux

* Transformation des données en structures internes JavaScript

* Exécution de la fonctionnalité correspondant à l’option CLI

* Affichage des résultats ou génération de fichiers de sortie