# Historique des modifications
|Date|Version|Description|Auteurs|
|-------|-------|-------|-------|
2017-12-21|1.0|Création du document|Étudiants du cours INF1583 Aut 2017 à l'Université du Québec en Outaouais|
a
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

  8. [Brat](#brat)

III. [Glossaire](#glossaire)

IV. [Contraintes d’ordre général](#contraintes)

V. [Évolution de l'application](#evolution)

<a name="introduction"></a>
# I Introduction
L'application UQO-annotator permettra de modifier des fichiers .xmi avec annotations produites par l'outil [cTakes](http://ctakes.apache.org/) ([exemple](inputData.xml) d'un fichier produit par cTakes) ou annoter des fichiers texte. Dans son fonctionnement, UQO-annotator sera similaire à l'outil [brat](http://brat.nlplab.org/index.html). Ses fonctionnalités incluent la création/suppression d'annotations et la gestion d'annotateurs par projet.

Dans l’application, un projet n’est autre qu’un corpus de fichiers texte. Chaque projet possède ses propres annotations.

L’application n’est pas réservée à un seul domaine d’application - elle sera utile dans multiples contextes où l’utilisation des annotations est nécessaire. En particulier, elle s’intègre bien dans un contexte de recherche et d’apprentissage à partir de textes écrits.

Par exemple, le département de pédiatrie d’un hôpital universitaire pourrait créer un corpus comportant les notes médicales de ses patients, puis les annoter selon des annotations comme l'entité “symptôme” et "diverses maladies". Il serait ensuite possible, par exemple, pour un étudiant en pédiatrie de retrouver tous les symptômes associés au patients où l’annotation “diabète” apparaît dans son dossier.
Une utilisation future de l’application pourrait exploiter les bénéfices de l’apprentissage automatique afin de trouver des liens auparavant inconnus entre certains symptômes et maladies.

On suppose qu’un utilisateur type n’a pas nécessairement d’expertise particulière en informatique et le logiciel doit donc être assez intuitif.

<a name="exigences"></a>
# II Spécification des exigences

<a name="fonctionnement"></a>
## 1. Fonctionnement général

**1.1.** L’application doit être disponible sur le web.

**1.2.** L’application doit prendre en compte les différents problèmes d’accès concurrent.

**1.3.** On distingue quatre types d’utilisateurs pour cette application.

| Utilisateurs  | Fonctions |
| ------------- | ------------- |
| Administrateur du système  | Il doit pouvoir gérer les administrateurs de projet  |
| Administrateur du projet  | Il doit pouvoir créer un projet, gérer les annotateurs du projet, gérer les annotations du projet, gérer les documents du projet  |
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

- un ou plusieurs fichiers qui définissent les annotations

- les fichiers texte .txt à annoter

- les fichiers correspondants xml [.xmi](https://uima.apache.org/d/uimaj-2.10.1/references.html#ugr.ref.xmi)
  qui contiennent les annotations et qui ont été produits soit par l'outil cTakes soit par l'outil d'annotation.

**3.2.** Il doit pouvoir modifier et supprimer les annotations du projet.

**3.3.** Il doit pouvoir ajouter de nouveaux utilisateurs (annotateurs) de projet.

**3.4.** Il a aussi tous les droits d'annotateur.

<a name="annotateur"></a>
## 4. Annotateur

**4.1.** Il doit pouvoir sélectionner un fichier à annoter si ce fichier fait partie de son projet.

**4.2.** Il doit pouvoir visualiser les annotations existantes.

**4.3.** Il doit pouvoir supprimer une annotation existante.

**4.4.** Il doit pouvoir ajouter une nouvelle annotation à partir d'un texte sélectionné.

**4.5.** Plusieurs annotations peuvent être associées au même texte.

<a name="lecteur"></a>
## 5. Lecteur

**5.1.** Il doit pouvoir visualiser les différentes annotations d’un corpus de texte.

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
## 7. Interfaces externes

**7.1.** Interface d’authentification des utilisateurs

Cette interface est la porte d’entrée du logiciel et sert à récupérer les informations de l’utilisateur en question.<br/>
Source de données : Les données en relations avec les utilisateurs sont récupérées directement de la base de données en place.<br/>
Relation avec les autres interfaces : Cette interface définit les droits que l’utilisateur a lorsque sa session est commencée.

**7.2.** Interface de sélection du répertoire

Cette interface permet la sélection du projet et du fichier qui sera ouvert. Elle permet aussi d’importer un nouveau fichier texte.<br/>
Source et destination de données : Les données sont récupérées et importées directement de la base de données en place.<br/>
Relation avec les autres interfaces : Cette interface définit ce qui sera ouvert dans l’interface de manipulation des données.

**7.3.** Interface d’administrateur de projet

Cette interface permet à l’administrateur d’ajouter des annotateurs à son corpus.<br/>
Source et destination de données : Toutes données modifiées ou ajoutées (permissions et utilisateurs) proviennent de la base de données en place.<br/>
Relation avec les autres interfaces : Cette interface en affecte plusieurs dont l’interface de manipulation des données.

**7.4.** Interface de manipulation des données

Cette interface permet de visualiser le fichier xml et de lui appliquer des annotations.<br/>
Destination de données : Toutes données modifiées prennent effet directement dans la base de données en place.<br/>
Relation avec les autres interfaces : Cette interface est dépendante de l’interface de création d'annotation.

**7.5.** Interface de création d'annotation

Cette interface permet la création/suppression/modification d'entités et d'attributs par l'administrateur de projet.

**7.6.** Interface de l’administrateur système

<a name="brat"></a>
## 8. Brat
**8.1.** Entité
**8.1.1** Format
| Champs | Description | Type |
| ------ | ----------- | ---- |
| type | Le nom de l'entité | string |
| labels | Les labels sont utilisées lors de l'affichage de l'annotation | string |
| bgColor | La couleur de l'annotation dans le texte | string |
| borderColor | La couleur de la bordure de l'annotation | string |
**8.1.2** Exemple
```javascript

var collData = {
    entity_types: [{
            type   : 'Person',
            labels : ['Person', 'Per'],
            bgColor: '#7fa2ff',
            borderColor: 'darken'
    }]
};
```
**8.2.** Attribut
**8.3.** Relation
**8.4.** Événement


<a name="glossaire"></a>
# III Glossaire
| Rôles | Description |
| :---: | ----------- |
| Administrateur | Un utilisateur créateur d’un projet. Celui-ci peut déterminer les annotations associées au corpus, ajouter des annotateurs au projet, et importer des fichiers textes au corpus. Tous les privilèges accordés aux annotateurs sont étendus à l’administrateur. |
| Administrateur de projet | Celui-ci peut ajouter des administrateurs de projet et est responsable des considérations techniques du système (p. ex. régler les problèmes de connexion, etc.) |
| Annotateur | Un utilisateur ayant les droits d’accès à un corpus et ajouter des annotations aux documents du corpus selon les annotations appartenant au projet. Tous les privilèges accordés aux lecteurs sont étendus aux annotateurs. |
| Lecteur | Un utilisateur quelconque qui accède à la partie publique de l’application via le web. |

| Termes | Description |
| :----: | ----------- |
| Projet | Collection des textes (documents UIMA), avec leurs annotations respectives, comprises dans un projet. |
| Corpus | L’ensemble des utilisateurs (administrateur, annotateurs), des annotation et des textes qui sont associés au même au projet. |
| Texte de corpus | Le fichier texte ou le fichier de format UIMA. |
| Annotation | Regroupement des concepts d'entité, de relation, d'événement et d'attribut. Une annotation produit aussi un symbole visuel sur le texte en question, soit le surlignage du texte visé et une note indiquant l'annotation spécifiée. |
| Entité | Représente une abstraction que l'on considère comme une réalité. L'entité est utilisé pour annoter un mot ou une partie du texte.  |
| Attribut | Permet l'ajout d'information sur une entité. Par exemple, on pourrait avoir un texte contenant trois instances de l'entité "Personne". Si l'une d'entre elle est célèbre, on y ajouterais l'attribut "Célèbre". |
| Relation | Permet une liaison binaire entre deux annotations afin de créer une dépendance. La relation peut être unilatérale et bilatérale |
| Événement | Définisse une relation n-aire entre des annotations (entité ou évenement). Un événement sert à marquer des choses qui se sont produites dans un texte. |

<a name="contraintes"></a>
# IV Contraintes d’ordre général
- Tout le cheminement (cahier de charges, plan de tests, code, ...) doit être partagé sur GitHub.

- L'application doit fonctionner au moins sur les navigateurs Chrome et Firefox.

- L'application sera développée en utilisant soit la plateforme de développement Firebase, soit Docker sur un VPS Linux, soit ... .

<a name="evolution"></a>
# V Évolution de l'application

- Traitement des situations où deux annotateurs ne sont pas en accord (e.g. niveau de certitude).