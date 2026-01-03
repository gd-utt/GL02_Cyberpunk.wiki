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

* Cloner le dépôt du projet : _git clone <url_du_depot>_

* Se placer dans le répertoire du projet : _cd sru-tool_

* Installer les dépendances : _npm install_

Une fois ces étapes terminées, SRU-Tool est prêt à être utilisé.

##
## 4. Lancer SRU-Tool

SRU-Tool se lance depuis un terminal à l’aide de la commande générique suivante : _node sru-tool.js [options] <fichier.cru>_

Pour afficher l’aide et la liste des options disponibles : _node sru-tool.js --help_


Le fichier .cru à analyser doit être fourni en paramètre lors de l’exécution.

##
## 5. Format du fichier CRU

Les données utilisées par SRU-Tool sont fournies sous la forme d’un fichier .cru.

**Organisation générale**

Les matières sont déclarées par une ligne commençant par +. Par Exemple : +GL02

Chaque créneau de cours est décrit sur une ligne distincte. Voici un exemple de ligne de cours :  1,CM,P=30,H=L H=08:00-10:00,1,C006//

Signification des champs : 

* CM / TD / TP : type de cours
* P=30 : capacité maximale de la salle
* H=L : jour (L = lundi)
* H=08:00-10:00 : horaire
* C006 : salle

Un exemple complet de fichier est fourni dans sample.cru.

##
## 6.Fonctionnalités disponibles

### 6.1 Rechercher les salles associées à un type de cours

Affiche les salles utilisées pour un type de cours donné (CM, TD ou TP). Ligne de commande en bash : 

* node sru-tool.js --cours CM emploi.cru

### 6.2 Afficher les créneaux libres d’une salle

Affiche les créneaux où une salle donnée est libre. Linge de code en bash : 

* node sru-tool.js --salle C006 emploi.cru

### 6.3 Trouver les salles libres pour un créneau donné

Affiche les salles disponibles pour un créneau précis, indiqué sous la forme _<jour>/<heure_debut>/<heure_fin>_. Ligne de commande en bash : 

* node sru-tool.js --salleCreneau L/10:00/12:00 emploi.cru

### 6.4 Connaître la capacité maximale d’une salle

Affiche la capacité maximale enregistrée pour une salle. Ligne de commande en bash : 

* node sru-tool.js --capaciteMax C006 emploi.cru

### 6.5 Vérifier la cohérence des données

Vérifie la cohérence du fichier .cru (heures invalides, chevauchements de créneaux, etc.). Ligne de commande en bash : 

* node sru-tool.js --verif emploi.cru

### 6.6 Générer une synthèse de l’occupation des salles

Génère un fichier CSV et un graphique PNG représentant le taux d’occupation des salles. Ligne de commande en bash : 

* node sru-tool.js --genererSynthetic emploi.cru

### 6.7 Classer les salles par capacité

Affiche les salles triées par capacité maximale. Ligne de commande en bash : 

* node sru-tool.js --classement emploi.cru

### 6.8 : Générer un calendrier iCalendar

Génère un fichier .ics contenant les créneaux d’un cours répétés chaque semaine entre deux dates. Ligne de commande en bash : 

* node sru-tool.js --iCalendar GL02 2025-02-10 2025-05-20 emploi.cru

