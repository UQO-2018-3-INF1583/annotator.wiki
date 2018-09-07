# Historique des modifications
|Date|Version|Description|Auteurs|
|-------|-------|-------|-------|
2017-12-21|1.0|Création du document|Étudiants du cours INF1583 Aut 2017 à l'Université du Québec en Outaouais|

# Table des matières
I. [Introduction](#introduction)

II. [Spécification des exigences](#exigences)

  1. [Fonctionnement général](#fonctionnement)

  2. [Administrateur du système](#admin)

  3. [Administrateur de projet](#projet)

  4. [Annotateur](#annotateur)

  5. [Lecteur](#lecteur)

  6. [Sécurité](#securite)

  `` `` 6.1. [Connexion et authentification](#connexion)

  `` `` 6.2. [L'accès au documents](#acces)

  7. [Interfaces externes](#interfaces)

III. [Glossaire](#glossaire)

IV. [Contraintes d’ordre général](#contraintes)

V. [Évolution de l'application](#evolution)

<a name="introduction"></a>
# I Introduction
L'application UQO-annotator permettra de modifier des fichiers .xmi avec annotations produites par l'outil [cTakes](http://ctakes.apache.org/) ([exemple](inputData.xml) d'un fichier produit par cTakes) ou annoter des fichiers texte. Dans son fonctionnement, UQO-annotator sera similaire à l'outil [brat](http://brat.nlplab.org/index.html). Ses fonctionnalités incluent création/suppression de catégories, création/suppression d'annotations, gestion d'annotateurs par projet.

Dans l’application, un projet n’est autre qu’un corpus de fichiers texte. Chaque projet possède ses propres catégories d’annotations. Une annotation peut être définie dans une ou plusieurs catégories.

L’application n’est pas réservée à un seul domaine d’application - elle sera utile dans multiples contextes où l’utilisation des annotations est nécessaire. En particulier, elle s’intègre bien dans un contexte de recherche et d’apprentissage à partir de textes écrits.
Par exemple, le département de pédiatrie d’un hôpital universitaire pourrait créer un corpus comportant les notes médicales de ses patients, puis les annoter selon les catégories “symptôme” et diverses maladies. Il serait ensuite possible, par exemple, pour un étudiant en pédiatrie de retrouver tous les symptômes associés au patients où l’annotation “diabète” apparaît dans son dossier.
Une utilisation future de l’application pourrait exploiter les bénéfices de l’apprentissage automatique afin de trouver des liens auparavant inconnus entre certains symptômes et maladies.

On suppose qu’un utilisateur type n’a pas nécessairement d’expertise particulière en informatique et le logiciel doit donc être assez intuitif.

<a name="exigences">

# II Spécification des exigences

</a>

<a name="fonctionnement"></a>
## 1. Fonctionnement général

**1.1.** L’application doit être disponible sur le web.

**1.2.** L’application doit prendre en compte les différents problèmes d’accès concurrent.

**1.3.** On distingue quatre types d’utilisateurs pour cette application.

| Utilisateurs  | Fonctions |
| ------------- | ------------- |
| Administrateur du système  | Il doit pouvoir gérer les administrateurs de projet  |
| Administrateur du projet  | Il doit pouvoir créer un projet, gérer les annotateurs du projet, gérer les catégories d’annotation, gérer les documents du projet  |
| Annotateur  | Il doit pouvoir consulter et annoter un document |
| Lecteur  | Il doit pouvoir consulter les documents annotés |
<p align="center">Table: Rôles des utilisateurs</p>


**1.4.** L’application doit offrir la possibilité de consulter les statistiques sur les documents annotés.

<a name="admin"></a>

## 2. Administrateur du système

**2.1.** Il doit pouvoir créer un compte d'administrateur de projet pour chaque projet.

**2.2.** Il a aussi tous les droits d'administrateur de projet.

<a name="projet"></a>

## 3. Administrateur de projet

**3.1.** Il doit pouvoir définir le corpus à annoter (téléverser ses documents).

**3.1.1.** Un corpus contient les fichiers suivants:

- un ou plusieurs fichiers qui définissent les catégories d'annotation ( [Type System Descriptors](https://uima.apache.org/d/uimaj-2.10.1/references.html#ugr.ref.xml.component_descriptor.type_system) )

- les fichiers texte .txt à annoter

- les fichiers correspondants xml [.xmi](https://uima.apache.org/d/uimaj-2.10.1/references.html#ugr.ref.xmi)
  qui contiennent les annotations et qui ont été produits soit par l'outil cTakes soit par l'outil d'annotation.

**3.2.** Il doit pouvoir modifier les catégories du projet.

**3.3.** Il doit pouvoir ajouter de nouveaux utilisateurs (annotateurs) de projet.

**3.4.** Il a aussi tous les droits d'annotateur.

<a name="annotateur"></a>

## 4. Annotateur

**4.1.** Il doit pouvoir sélectionner un fichier à annoter si ce fichier fait partie de son projet.

**4.2.** Il doit pouvoir visualiser les annotations existantes d'une catégorie donnée et les textes correspondants. 

**4.3.** Il doit pouvoir supprimer une annotation existante.

**4.4.** Il doit pouvoir ajouter une nouvelle annotation à partir d'un texte sélectionné.

**4.5.** Plusieurs annotations peuvent être associées au même texte.

<a name="lecteur"></a>

## 5. Lecteur

**5.1.** Il doit pouvoir visualiser les différentes annotations d’un corpus de texte et les catégories qui en découlent.

**5.2.** Il a la possibilité de télécharger un fichier ou un corpus entier avec ses différentes annotations.

<a name="securite"></a>

## 6. Sécurité

<a name="connexion"></a>

**6.1.** Connexion et authentification

**6.1.1.** L’application doit permettre à un utilisateur de se connecter grâce à son compte d’utilisateur et un mot de passe de manière efficace.

**6.1.2.** L’application doit permettre de restaurer le mot de passe en cas de perte.

<a name="acces"></a>

**6.2.** L'accès au documents

**6.2.1.** L’application doit permettre de gérer les accès et les restrictions aux projets et documents.

<a name="interfaces"></a>

## 7. Interfaces

<a name="7.1"></a>

### **7.1.** Authentification des utilisateurs

<u>Interactions</u> : Cette interface est la porte d’entrée du logiciel et sert à récupérer les informations de l’utilisateur en question grâce à une authentication par email ou grâce à différents réseaux sociaux. De plus c'est ici qu'un utilisateur peur demander à réinitialiser leurs mot de passe. 

<u>Source de données</u> : Base de données et API de réseau sociaux.

<u>Relation avec les autres interfaces</u> : Cette interface définit les droits que l’utilisateur a lorsque sa session est commencée.

<a name="7.2"></a>

### **7.2.** Sélection du projet

<u>Interactions</u> : Cette interface permet la sélection du projet et du fichier qui sera ouvert. Elle permet aussi d’importer un nouveau fichier texte et de voir les différentes annotations disponible dans celui-ci.

<u>Source et destination de données</u> : Base de données.

<u>Relation avec les autres interfaces</u> : Cette interface définit ce qui sera ouvert dans l’interface [**7.4**](#7.4).

<a name="7.3"></a>

### **7.3.** Administration de projet

<u>Interactions</u> : Cette interface permet à l’administrateur d’ajouter des annotateurs à son corpus.

<u>Source et destination de données</u> : Base de données.

<u>Relation avec les autres interfaces</u> : Cette interface en affecte plusieurs dont l’interface [**7.4**](#7.4).

<a name="7.4"></a>

 ### **7.4.** Manipulation de projets

<u>Interactions</u> : Cette interface permet à un utilisateur de visualiser le fichier sélectionner et de lui appliquer des annotations qui ont été défini.

<u>Source et destination de données</u> : Base de données et directement dans les données présentes dans le client.

<u>Relation avec les autres interfaces</u> : Cette interface est dépendante de l’interface [**7.5**](#7.5) et est choisi dans d'interface [**7.2**](#7.2).

<a name="7.5"></a>

### **7.5.** Gestion des annotations

<u>Interactions</u> : Cette interface permet de modifier les annotations disponible sur un projet spécifique.

<u>Source et destination de données</u> : Base de données.

<u>Relation avec les autres interfaces</u> :

<a name="7.6"></a>

### **7.6.** Administration du système

<u>Interactions</u> : Cette interface permet de visualiser/modifier les utilisateurs du systèmes, les projets, les annotations disponible dans les projets et certaine valeurs par défaut et d'assigner des administrateurs de projet sur un projet.

<u>Source et destination de données</u> : Base de données.

<u>Relation avec les autres interfaces</u> : Cette interfaces interagis avec la plupart des autres interfaces.

<a name="brat"></a>

## 8. Brat

<a name="glossaire"></a>

# III Glossaire

* Administrateur de projet
  
  Un utilisateur créateur d’un projet. Celui-ci peut déterminer les catégories d’annotations associées au corpus, ajouter des annotateurs au projet, et importer des fichiers textes au corpus. Tous les privilèges accordés aux annotateurs sont étendus à l’administrateur.

* Administrateur de système

  Celui-ci peut ajouter des administrateurs de projet et est responsable des considérations techniques du système (p. ex. régler les problèmes de connexion, etc.)

* Annotateur
   
  Un utilisateur ayant les droits d’accès à un corpus et ajouter des annotations aux documents du corpus selon les catégories d’annotations appartenant au projet. Tous les privilèges accordés aux lecteurs sont étendus aux annotateurs.

* Annotation 

    Une annotation est de l’information ajouté à du texte qui amène plus de précision et fait des liens avec des concepts sans pour autant changer le contenu du texte initial.

  * Entité
  
      Une entité est une section de texte composé de mot qui a un début et une fin qui peut être référencé par d’autre annotation.

  * Type
  
      Une type est un nom que nous donnons à une entité pour la catégoriser (ex. personne, pays).

  * Relation
  
      Une relation est une liaison entre deux entités pour représenter une influence, une dépendance ou de l’information sur le lien qui unit plusieurs entités ensemble.     

  * Attribut
  
      Un attribut est de l’information supplémentaire qui peut être donné à une entité et qui peut avoir une valeur (ex. Nom, Âge).

  * Événemet
  
      Une relation N-air entre différente entité, ou chaque relation est accompagné d'un type (ex. Assasinat avec les arcs Victime et Assassin)

* Corpus
  
  L’ensemble des utilisateurs (administrateur, annotateurs), des catégories d’annotation et des textes qui sont associés au même au projet.

* Lecteur
  
  Un utilisateur quelconque qui accède à la partie publique de l’application via le web.

* Projet
  
  Collection des textes (documents UIMA), avec leurs annotations respectives, comprises dans un projet.

* Texte de corpus
   
  Le fichier texte ou le fichier de format UIMA.

<a name="contraintes"></a>

# IV Contraintes d’ordre général

* Tout le cheminement (cahier de charges, plan de tests, code, ...) doit être partagé sur GitHub.

* L'application doit fonctionner au moins sur les navigateurs Chrome et Firefox.

* L'application sera développée en utilisant soit la plateforme de développement Firebase, soit Docker sur un VPS Linux.

<a name="evolution"></a>

# V Évolution de l'application

* Traitement des situations où deux annotateurs ne sont pas en accord (e.g. niveau de certitude).