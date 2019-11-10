# 1. Introduction
## 1.1 Description du projet
L'application UQO-annotator permettra de modifier des fichiers .xmi avec annotations produites par l'outil cTakes (exemple d'un fichier produit par cTakes) ou d'annoter les fichiers texte.
Durant son fonctionnement, UQO-annotator sera similaire à l'outil Brat. Ses fonctionnalités incluent la création/suppression d'annotations et la gestion d'annotateur par projet.  L’application n’est pas réservée à un seul domaine d’application, elle sera utile dans plusieurs contextes où l’utilisation des annotations sera nécessaire. En particulier, elle s’intègre bien dans un contexte de recherche et d’apprentissage à partir des textes écrits. Notre équipe a pour but premier d’implémenter une manière d’avoir plusieurs annotateurs en même temps pour le même fichier.
## 1.2 Buts du plan de tests

Le but de ce plan de test est de valider l’ensemble des opérations d'annotation et les filtres d’affichage pour chaque membre du projet, tel qu’un annotateur ou un administrateur du projet. De plus, ce plan de test s'assurera que le fonctionnement est conforme aux exigences du cahier de charge.
## 1.3 Portée du plan de tests

Nom: UQO-annotator

Date: 2019-11-30

Numéro de version: 0.4.0
La finalité de ce test est de vérifier et valider le bon fonctionnement de la communication entre notre application et la base de données ainsi que le filtrage des informations en fonction de l’utilisateur qui fait les requêtes. Le but est de confirmer que les données(annotations) envoyées par chaque membre auront une visibilité restreinte grâce aux filtres implémentés lors de la phase de conception.

## 1.4 Références

Ref-1 : Cahier des charges (version 2.2), projet Application UQO-annotator, UQO, Département d'informatique et d'ingénierie, october 2018 

#2. Inventaire des tests

Les tests à effectuer: 

* TS.1(section 8.1 du cahier de charges) Vérification de sauvegarde des attributs associés à chaque annotation dans la base de données.
* TS.2(8.2.1) Vérifier que chaque annotateur du projet puisse voir seulement ses propres annotations.
* TS.3 (8.2.2) Vérifier que l’administrateur du projet puisse voir toutes les annotations du projet.
* TS.4 (8.2.2) Vérifier que l’administrateur du projet puisse traiter et valider les annotations du projet.
* TS.5(2.1.1 - 8.2.2) Vérifier que l’affichage des annotations validées soit visible uniquement lorsque l’administrateur du projet a validé le document.
* TS.6(2.1.1) Vérifier l’accès des lecteurs qui ne sont pas membres du projet initial et final en relation avec la section utilisateurs du cahier de charges.

# 3. Stratégie de tests

## 3.1.1 Intégrité de données / test unitaires

#### Test 1

| Objectif                |            TS.1 Vérification de sauvegarde des attributs associés à chaque annotation dans la base de données.            |
|------------------------------|:------------------------------------------------------------------------------------------------------------------------------------:|
| Technique                    |  * créer une annotation 	 * vérifier si l'annotation dans la base de données est la même que l'annotation sauvegardée préalablement.  |
| Critère de succès            | Les attributs associés aux annotations envoyés en écriture à la base de donnée correspondent à ceux qu’on a reçu lors de la requête. |
| Considérations particulières |                                                   Protéger l’Intégrité des données.                                                  |

## 3.1.2 Tests Fonctionnels

#### Test 2

| Objectif                |                                                   TS.2 Vérifier que chaque annotateur du projet puisse voir seulement ses propres annotations. Technique                                                  |
|------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Technique                    | * Se créer deux profils annotateur  	 * Annoter le même document avec chacun des profils 	 * Vérifier la permission de visibilité de chaque profil.(exclusivité des annotations à chaque profil individuel) |
| Critère de succès            |                                                                           Chaque annotateur ne voit que ses propres annotations.                                                                          |
| Considérations particulières |   Protéger l'accès des annotateurs afin qu’ils ne puissent pas visualiser l'annotation l’un de l’autre. Le but de cette contrainte est d’éviter d’influencer un annotateur avec une opinion extérieure.   |

#### Test 3

| Objectif                |                                                TS.3 Vérifier que l’administrateur du projet puisse voir tous les annotations du projet.                                                |
|------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Technique                    | * Créer au moins deux profils d’annotateur. 	 * Annoter le même document avec chacun des profils. 	 * Vérifier si l’administrateur du projet est capable de voir toutes les annotations. |
| Critère de succès            |                                                   L’administrateur du projet voit les annotations de tous les annotateurs du projet.                                                   |
| Considérations particulières |           Donner aux administrateur les droits d'accès en lecture et écriture aux projets.Ceci inclut la possibilité de visionner toutes les annotations courantes au projet.          |

#### Test 4

| Objectif                |                                     TS.4 Vérifier que l’administrateur du projet puisse traiter(valider et rejeter) les annotations du projet.                                    |
|------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Technique                    | * Vérifier si l’administrateur voit tous les annotations des annotateurs. 	 * Vérifier si l’administrateur est capable d’interagir avec l’interface afin de valider ou rejeter une annotation. |
| Critère de succès            |                                         L’administrateur est capable de valider ou rejeter une annotation puis la sauvegarder dans la base de données.                                        |
| Considérations particulières |                                                        Donner aux administrateur les droits d'accès en lecture et écriture aux projets.                                                       |

#### Test 5

| Objectif                | TS.5 Vérifier que l’affichage des annotations validées soit visible uniquement lorsque l’administrateur du projet a validé le document. |
|------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Technique                    |* Création d'un profil de lecteur. <br> <br>* Consulter le document.                                      |
| Critère de succès            |                          Consulter le document final pour s'assurer que toutes les annotations sont affichées.                          |
| Considérations particulières |               Donner aux membres les droits d'accès de lecture aux projets après avoir été validé par les administrateurs.              |

#### Test 6

| Objectif 	| TS.6 Vérifier l’accès des lecteurs qui ne sont pas membres du projet initial et final en relation avec la section utilisateurs du cahier de charges 	|
|------------------------------	|:---------------------------------------------------------------------------------------------------------------------------------------------------:	|
| Technique 	| * Visionner un projet en tant que non-membre.<br> <br>* Être incapable d’effectuer d’autres taches que la lecture du corpus. 	|
| Critère de succès 	| Le lecteur peut voir une version lisible annotée du corpus. 	|
| Considérations particulières 	| Test fonctionnel vérifiant le fonctionnement du filtre associé au bouton de visionnement des corpus. 	|

### 3.1.7 Outils

OUT1.SonarQube

OUT2.Make

OUT3.Jasmine


# 4. Cas de tests

## 4.1 <Cas 1> Implémenter les nouvelles fonctionnalités:
### 4.1.1 Objet du test
Fait références à l’implémentation de nouvelles fonctionnalités dans l’interface d’annotation : Par ce test on veut contrôler toute les entités ,les attributs, les relations et événements ajoutés dans l’interface brat.
### 4.1.2 Scénario de test

| Étape 	| Point de contrôle? 	| Description 	| Valeur à saisir 	|
|-------	|:------------------:	|----------------------------------------------------	|----------------------------------------------	|
| 1 	| non 	| L'utilisateur ajoute une entité 	| une nouvelle entité 	|
| 2 	| non 	| L'utilisateur ajoute un attribut 	| un nouvel attribut 	|
| 3 	| non 	| L'utilisateur ajoute une relation ou un évenement. 	| une nouvelle relation ou un nouvel évenement 	|

### 4.1.3 Points de contrôle

| Point de controle 	| Valeur Observée 	| Valeur attendue 	|
|-------------------	|--------------------------------------------------	|----------------------------------------------------------------------------------------------------------------------------------------	|
| non 	| l'utilisateur sélectionne une nouvelle interface 	| l'entité est ajoutée dans l'interface 	|
| non 	| l'utilisateur ouvre la page d'annotation 	| les relations et événements sont présents sur la nouvelle page 	|
| oui 	| l'utilisateur sélectionne une zone de texte 	| l’interface brat s’ouvre et on retrouve toutes les données (entités et attributs) qui se sont ajoutées  sur celle qui existaient déjà. 	|

## 4.2 <Cas 2> Mise en place des filtres
Fait référence à tous les filtres qui doivent être ajoutés dans le fichier annotateur.component.ts. : par ce test, on veut contrôler l’affichage de toutes les annotations qui n’ont pas été traitées ou validées par l’administrateur ainsi que,  l’affichage de toutes les  annotations des différents annotateurs dépendant du UserID.

### 4.2.1 Scénario de test

| Étape 	| Point de contrôle? 	| Description 	| Valeur à saisir 	|
|-------	|:------------------:	|------------------------------------------------------------------	|----------------------------------------------------	|
| 1 	| oui 	| l'administrateur  affiche une annotation non validee 	| une nouvelle annotation non valide 	|
| 2 	| oui 	| l'administrateur affiche une annotation non traitée 	| une nouvelle annotation non traitée 	|
| 3 	| non 	| L'administrateur affiche des annotations qui dépendent de UserID 	| une nouvelle annotation de l’utilisateur identifié 	| 

### 4.2.2 Points de contrôle


| Point de contrôle 	| Valeur Observée 	| Valeur attendue 	|
|-------------------	|---------------------------------------------------------------------	|----------------------------------------------------------------------------------------------------	|
| oui 	| l'administrateur sélectionne un fichier et l’ouvre 	| l’annotation non valide est affiché 	|
| oui 	| l'administrateur clique sur suppression de l’annotation non valide. 	| la confirmation de la suppression de l’annotation non valide est affichée. 	|
| oui 	| l’administrateur sélectionne l’annotation de l'user ID 	| le fichier annotateur.component.ts s’ouvre et on retrouve toute les entités et attributs  ajoutés. 	|

## 4.3 <Cas 3> valider la fonctionalité du visionement des annotations par l'admininstrateur de projet

### 4.3.1 Objet du test
* valider le visionnement de multiples annotations sur un seul document du corpus
* rendre accessible/visible toutes les annotations à l'administrateur de projet
* vérifier le processus de classification/triage des annotations
* vérifier l'intégrétité de l'implémentation de la fonction pour créer le document "final/lisible"

### 4.3.2 Scénario de test

| Étape 	| Point de contrôle? 	| Description 	| Valeur à saisir 	|
|-------	|:------------------:	|------------------------------------------------------------------	|----------------------------------------------------	|
| 1 	| non 	| création et association de 2 annotateurs différents a un projet 	| N/A	|
| 2 	| non 	| ajout d'annotations par les 2 annotateurs indépendament 	| N/A	|
| 3 	| oui 	| valider l'ajout des annotations/documents annotés dans la BD 	| N/A 	| 
| 4		| non 	| se connecter en tant qu'administrateur du projet | N/A |
| 5		| oui	| ouvrir un document ayant plusieurs annotations | N/A	|

### 4.3.3 Points de contrôle

| Point de controle 	| Valeur Attendue 	|
|-------------------	|---------------------------------------------------------------------	|
|  | association de deux uid a un projet. Création de deux AnnotatedDocuments dans la base de données	|
| 	| ajout des annotations au nouveau document par chaque (2) annotateurs 	|
| 	| documents contiennent les annotations ajoutées	|
|  | N/A |
|  | acceder au document ayant plusieurs annotations et confirmer la présence de multiples annotations	|


