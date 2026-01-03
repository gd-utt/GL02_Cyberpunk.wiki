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

des résultats textuels directement affichés à l’écran ;

des fichiers de sortie (CSV, graphiques, calendriers) selon les options utilisées.

## Licence
Ce projet est sous la licence MIT, voir le fichier de licence pour plus de détails.

## Description : Software aims and principles
**SRU-Tool** est un utilitaire en ligne de commande (CLI) conçu pour faciliter la gestion et l'analyse des emplois du temps au format **.cru**.

L'objectif principal du logiciel est de fournir une interface rapide pour extraire des informations pertinentes des fichiers de données brutes. Ses principes reposent sur la simplicité d'utilisation via le terminal et la génération de visualisations claires.

Les fonctionnalités principales incluent :
* La consultation des salles associées à un type de cours spécifique.
* La recherche de créneaux libres pour une salle ou un horaire donné.
* La vérification de la cohérence des données (détection de conflits).
* L'analyse synthétique de l'occupation des salles (avec génération de graphiques).
* Le classement des salles par capacité.

## Utilisation

### Execution
Le programme s'exécute via **Node.js**.

**Commande générique :**
```bash
node sru-tool.js [options] <fichier.cru>
```
**Format du fichier ```.cru```**
Le fichier est organisé par matières, annoncées par un ```+```
Exemple : +GL02

Puis chaque cours est une ligne du type : ```1,CM,P=30,H=L H=08:00-10:00,1,C006//```
- type : ``CM`` / ``TD`` / ``TP``
- capacité : ``P=30`` 
- jour ``H=L``
- horaires :  ``H=08:00-10:00``
- salle ``C006``

Un exemple de CRU est donné dans le fichier ``sample.cru``

Pour obtenir de l'aide: 
```bash
node sru-tool.js --help
```
**Options disponibles**

--cours <type>  
Affiche les salles utilisées par un CM, TD ou TP.
Exemple : 
```bash
node sru-tool.js --cours CM emploi.cru
```

--salle <nom>  
Affiche les créneaux où une salle est libre.

--salleCreneau <jour/hdeb/hfin>  
Affiche les salles libres pendant un créneau donné.
Exemple : 
```bash
node sru-tool.js --salleCreneau L/10:00/12:00 emploi.cru
```

--capaciteMax <salle>  
Affiche la capacité maximale d’une salle.

--verif  
Vérifie la cohérence du fichier .cru : heures invalides, chevauchements
dans une même salle, etc.

--genererSynthetic  
Produit un fichier CSV et un graphique PNG donnant le taux d'utilisation
de chaque salle.

--classement  
Affiche les salles triées par capacité maximale.

--iCalendar <course> <date_debut> <date_fin>
Génère un fichier .ics (iCalendar) contenant tous les créneaux du cours
indiqué, répétés chaque semaine entre les deux dates.
Exemple :
```bash
node sru-tool.js emploi.cru -ical GL02 2025-02-10 2025-05-20 emploi.cru
```

**Installation (Si nécessaire)**
Si vous installez le projet pour la première fois:
 - Prérequis : Assurez-vous d'avoir Node.js (version 16+) et Git installés.
 - Cloner le dépôt et installer les dépendances :
 
```bash
git clone <url_repo>
cd sru-tool
npm install
```

## Lien vers documentation supplémentaire
- https://caporal.io/guide/
- https://vega.github.io/vega-lite/tutorials/getting_started.html

## Dépendances 

**Environnement**
- Node.js >= 16
- Git (pour GitLab)

**Module et Librairie**
Le projet utilise les modules Node.js suivants :

-```fs(module natif)``` Gestion des opérations de lecture/écriture de fichiers.

-```commander``` Pour l'analyse et la gestion des arguments en ligne de commande.

-```vega``` et ```vega-lite``` Bibliothèques de visualisation de données pour la génération des graphiques synthétiques.
