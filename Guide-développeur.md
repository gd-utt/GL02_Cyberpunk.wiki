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

1. Analyse des arguments passés en ligne de commande (commander)

2. Lecture du fichier .cru (fs)

3. Parsing du contenu du fichier :

* identification des matières

* extraction des créneaux

4. Transformation des données en structures internes JavaScript

5. Exécution de la fonctionnalité correspondant à l’option CLI

6. Affichage des résultats ou génération de fichiers de sortie

##
## 5. Gestion des fonctionnalités (vue développeur)

Chaque fonctionnalité correspond à une option CLI et à un traitement spécifique dans sru-tool.js.

Exemples :

* --cours : filtrage des créneaux par type de cours

* --salle : calcul des créneaux libres pour une salle donnée

* --salleCreneau : filtrage des salles disponibles sur un intervalle donné

* --capaciteMax : calcul de la capacité maximale par salle

* --verif : détection d’heures invalides et de chevauchements

* --genererSynthetic : génération d’un CSV et d’un graphique PNG

* --classement : tri des salles par capacité

* --iCalendar : génération d’un fichier .ics avec répétition hebdomadaire

##
## 6. Génération des fichiers de sortie

Selon l’option utilisée, SRU-Tool peut produire :

* des fichiers CSV (statistiques d’occupation),

* des graphiques PNG (visualisation),

* des fichiers ICS (agenda iCalendar).

Les fichiers sont générés à l’aide du module fs, dans le répertoire courant. 

##
## 7. Tests

Le projet SRU-Tool inclut des tests automatisés regroupés dans le dossier tests/, principalement dans le fichier sru.test.js.

Ces tests exécutent le programme en mode ligne de commande à l’aide d’appels système (execSync) et utilisent le fichier sample.cru comme jeu de données de référence. Ils permettent de vérifier à la fois la sortie console du programme et la génération de fichiers sur le système de fichiers.

Les fonctionnalités actuellement testées incluent notamment :

* la vérification de la cohérence du fichier (--verif),

* la recherche des salles associées à un type de cours (--cours),

* le calcul de la capacité maximale d’une salle (--capaciteMax),

* la recherche de salles libres sur un créneau (--salleCreneau),

* le classement des salles par capacité (--classement),

* la génération de fichiers CSV et graphiques (--genererSynthetic),

* la génération d’un fichier iCalendar (--iCalendar), dont la structure minimale et le nombre d’événements sont vérifiés.

Les tests effectuent également un nettoyage automatique des fichiers générés (CSV, PNG, ICS) afin d’éviter toute pollution du dépôt après exécution.

Ils constituent des tests end-to-end représentatifs de l’utilisation réelle du logiciel.
Des améliorations possibles incluent l’ajout de tests pour certaines options non couvertes, la vérification systématique de tous les fichiers générés et la gestion de cas d’erreur.

