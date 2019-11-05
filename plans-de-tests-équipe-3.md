1. Introduction
1.1 Description du projet
[Expliquer brièvement votre projet. Par exemple, le but de ce projet, le client, les objectifs ainsi que les besoins d’affaires qu’il cible.]
L'application UQO-annotator permettra de modifier des fichiers .xmi avec annotations produites par l'outil cTakes (exemple d'un fichier produit par cTakes) ou d'annoter les fichiers texte. Durant son fonctionnement, UQO-annotator sera similaire à l'outil Brat. Ses fonctionnalités incluent la création/suppression d'annotations et la gestion d'annotateur par projet.  L’application n’est pas réservée à un seul domaine d’application, elle sera utile dans plusieurs contextes où l’utilisation des annotations sera nécessaire. En particulier, elle s’intègre bien dans un contexte de recherche et d’apprentissage à partir des textes écrits. Notre équipe a pour but premier d’implémenter une manière d’avoir plusieurs annotateurs en même temps pour le même fichier.
1.2 Buts du plan de tests
[Décrivez les objectifs de ce document.
Par exemple, les buts d’un plan de tests pour une application comptable pourraient être de valider que l’ensemble des opérations mathématiques soit valide et que l’interface entre le logiciel et le système ERP de la firme fonctionne adéquatement.]
Le but de ce plan de test est de valider l’ensemble des opérations d'annotation et les filtres d’affichage pour chaque membre du projet, tel qu’un annotateur ou un administrateur du projet. De plus, ce plan de test s'assurera que le fonctionnement est conforme aux exigences du cahier de charge.
1.3 Portée du plan de tests
[Décrivez la portée de ce plan; ce qui doit être dans le logiciel concerné. Vous devez fournir des détails sur le logiciel à tester, soit son nom, sa date ainsi que son numéro de version.
Dans le cas d’un logiciel qui effectue la paye des employés, la portée de tests pourrait être la validation de la communication entre l’application et le système de la banque.
La portée représente la ou les parties de votre application qui doivent être testées.]
Nom: UQO-annotator
Date: 2019-11-30
Numéro de version: 0.0.0
La finalité de ce test est de vérifier et valider le bon fonctionnement de la communication entre notre application et la base de données ainsi que le filtrage des informations en fonction de l’utilisateur qui fait les requêtes. Le but est de confirmer que les données(annotations) envoyées par chaque membre auront une visibilité restreinte grâce aux filtres implémentés lors de la phase de conception.

1.4 Références
[Cette section doit énumérer tous les documents qui sont cités en référence pour produire ce plan. Spécifiez pour chaque document son identificateur, son titre, son ou ses auteur(s), la date, le numéro de version. 

Par exemple, il s'agit du cahier des charges, du document des spécifications et du document d'architecture qui ont servi à développer le code, 

Identifiez et numérotez les références en utilisant le préfixe REF.
Exemples :
Ref-1 : SEL (version 1.0), projet XYZ, Acme Inc, Département du développement logiciel, décembre 2011
Ref-2 : Document d’architecture (version 1.5), projet XYZ, Acme Inc, Département du développement logiciel, janvier 2012]
Ref-1 : Cahier des charges (version 2.2), projet Application UQO-annotator, UQO, Département d'informatique et d'ingénierie, october 2018 - quelle section en particulier? 
pt ajouter un lien direct au cahier de charges?
2. Inventaire des tests
Effectuer l’inventaire des éléments à tester dans le logiciel ainsi que les caractéristiques. Il s’agit de ce qui doit être testé. 
Par exemple, dans une application de gestion des dossiers étudiants, on pourrait vouloir tester que les notes doivent être entre 0 et 100 ou qu’une annulation de cours entraîne la suppression du cours dans un dossier.
Identifiez et numérotez les tests à effectuer en utilisant le préfixe TS.]
Les tests à effectuer
TS.1(section 8.1 du cahier de charges) Vérification de sauvegarde des attributs associés à chaque annotation dans la base de données.
TS.2(8.2.1) Vérifier que chaque annotateur du projet puisse voir seulement ses propres annotations.
TS.3 (8.2.2) Vérifier que l’administrateur du projet puisse voir toutes les annotations du projet.
TS.4 (8.2.2) Vérifier que l’administrateur du projet puisse traiter et valider les annotations du projet.
TS.5(2.1.1 - 8.2.2) Vérifier que l’affichage des annotations validées soit visible uniquement lorsque l’administrateur du projet a validé le document.
TS.6(2.1.1) Vérifier l’accès des lecteurs qui ne sont pas membres du projet initial et final en relation avec la section utilisateurs du cahier de charges
3. Stratégie de tests
[Expliquez l’approche à utiliser afin de créer les cas de tests pour chaque type de tests à effectuer ou portion de votre application, si votre application est divisée en différentes couches.]
3.1.1 Intégrité de données / test unitaires

Objectif:
[Que doit-on tester?]
TS.1 Vérification de sauvegarde des attributs associés à chaque annotation dans la base de données.
Technique:
[Comment et avec quoi doit-on tester? (ex : Fichiers de départ, configuration initiale, etc.)]
créer une annotation
vérifier si l'annotation dans la base de données est la même que l'annotation sauvegardée préalablement.

Critère de succès:
[Comment déterminer que le logiciel passe le test?]
Les attributs associés aux annotations envoyés en écriture à la base de donnée correspondent à ceux qu’on a reçu lors de la requête.
Considérations particulières:
[Notes spécifiques à ce type de test]
Protéger l’Intégrité des données.

3.1.2 tests Fonctionnels

Objectif:
[Que doit-on tester?]
TS.2 Vérifier que chaque annotateur du projet puisse voir seulement ses propres annotations.
Technique:
[Comment doit-on tester?]
Se créer deux profils annotateur 
Annoter le même document avec chacun des profils
Vérifier la permission de visibilité de chaque profil.(exclusivité des annotations à chaque profil individuel)

Critère de succès:
[Comment déterminer que le logiciel passe le test?]
Chaque annotateur ne voit que ses propres annotations.
Considérations particulières:
[Notes spécifiques à ce type de test]
Protéger l'accès des annotateurs afin qu’ils ne puissent pas visualiser l'annotation l’un de l’autre. le but de cette contrainte est d’éviter d’influencer un annotateur avec une opinion extérieure.




Objectif:
[Que doit-on tester?]
TS.3 Vérifier que l’administrateur du projet puisse voir tous les annotations du projet.
Technique:
[Comment doit-on tester?]
Créer au moins deux profils d’annotateur.
Annoter le même document avec chacun des profils
Vérifier si l’administrateur du projet est capable de voir toutes les annotations .

Critère de succès:
[Comment déterminer que le logiciel passe le test?]
L’administrateur du projet voit les annotations de tous les annotateurs du projet.
Considérations particulières:
[Notes spécifiques à ce type de test]
Donner aux administrateur les droits d'accès en lecture et écriture aux projets.Ceci inclut la possibilité de visionner toutes les annotations courantes au projet.




Objectif:
[Que doit-on tester?]
TS.4 Vérifier que l’administrateur du projet puisse traiter(valider et rejeter) les annotations du projet.
Technique:
[Comment doit-on tester?]
Vérifier si l’administrateur voit tous les annotations des annotateurs.
Vérifier si l’administrateur est capable d’interagir avec l’interface afin de valider ou rejeter une annotation.

Critère de succès:
[Comment déterminer que le logiciel passe le test?]
L’administrateur est capable de valider ou rejeter une annotation puis la sauvegarder dans la base de données

Considérations particulières:
[Notes spécifiques à ce type de test]
Donner aux administrateur les droits d'accès en lecture et écriture aux projets.




Objectif:
[Que doit-on tester?]
TS.5 Vérifier que l’affichage des annotations validées soit visible uniquement lorsque l’administrateur du projet a validé le document.
Technique:
[Comment doit-on tester?]
création d'un profil de lecteur.
consulter le document.

Critère de succès:
[Comment déterminer que le logiciel passe le test?]
consulter le document final pour s'assurer que toutes les annotations sont affichées.
vérification de l’assignation de l’état validé du projet


Considérations particulières:
[Notes spécifiques à ce type de test]
Donner aux membres les droits d'accès de lecture aux projets après avoir été validé par les administrateurs.








Objectif:
[Que doit-on tester?]
TS.6 Vérifier l’accès des lecteurs qui ne sont pas membres du projet initial et final en relation avec la section utilisateurs du cahier de charges

Technique:
[Comment doit-on tester?]
visionner un projet en tant que non-membre
être incapable d’effectuer d’autres taches que la lecture du corpus.

Critère de succès:
[Comment déterminer que le logiciel passe le test?]
le lecteur peut voir une version lisible annotée du corpus


Considérations particulières:
[Notes spécifiques à ce type de test]
-test fonctionnel vérifiant le fonctionnement du filtre associé au bouton de visionnement des corpus.




3.1.7 Outils
[Liste des outils à utiliser pour les tests. Dans le cadre de certain projet, il pourrait être nécessaire de devoir faire une ou plusieurs des activités suivantes :
Angular/Jasmine

Identifiez et numérotez les outils en utilisant le préfixe OUT.]
OUT1.SonarQube
OUT2.Make

4. Cas de tests
4.1 <Cas 1>
Implémenter les nouvelles fonctionnalités:
4.1.1 Objet du test
[Indiquez à quels tests de l’inventaire (section 2) ce cas de test fait référence. Il peut y en avoir plus d’un. De plus, expliquez ce qu’on veut contrôler par ce test.]
Fait références à l’implémentation de nouvelles fonctionnalités dans l’interface d’annotation : Par ce test on veut contrôler toute les entités ,les attributs, les relations et événements ajoutés dans l’interface brat.
 4.1.3 Scénario de test
[Étapes précises à appliquer par le testeur, avec les données de tests. Numérotez chacune des étapes à effectuer par le testeur. 
Les points de contrôle indiquent les endroits où vous devez comparer les résultats obtenus par vos tests et les valeurs attendues, représentant une exécution sans problèmes.]
Étape
Point de contrôle?
[Oui / Non]
Description
Valeur à saisir
1
non
l’utilisateur ajoute une entité
une nouvelle entité
2
non
l’utilisateur ajoute une attribu
une nouvelle attribut
3
non
l’utilisateur ajoute une relation ou un événement.
une nouvelle relation ou un nouvel événement.

4.1.3 Points de contrôle
[Inscrivez les valeurs obtenues aux différents points de contrôles.]
Point de contrôle
Valeur observée
Valeur attendue
non
l'utilisateur sélectionne une nouvelle interface 
l'entité est ajoutée dans l’interface


non
l’utilisateur ouvre une page d’annotation
les relations et événements sont présent sur la nouvelle page
oui
l’utilisateur sélectionne une zone de texte
l’interface brat s’ouvre et on retrouve toutes les données (entités et attributs) qui se sont ajoutées  sur celle qui existaient déjà.

4.2 <Cas 2> Mise en place des filtres
[Indiquez à quels tests de l’inventaire (section 2) ce cas de test fait référence. Il peut y en avoir plus d’un. De plus, expliquez ce qu’on veut contrôler par ce test.]
Fait référence à tous les filtres qui doivent être ajoutés dans le fichier annotateur.component.ts. : par ce test, on veut contrôler l’affichage de toutes les annotations qui n’ont pas été traitées ou validées par l’administrateur ainsi que,  l’affichage de toutes les  annotations des différents annotateurs dépendant du UserID.

4.2.1 Scénario de test
[Étapes précises à appliquer par le testeur, avec les données de tests. Numérotez chacune des étapes à effectuer par le testeur. 
Les points de contrôle indiquent les endroits où vous devez comparer les résultats obtenus par vos tests et les valeurs attendues, représentant une exécution sans problèmes.]
Étape
Point de contrôle?
[Oui / Non]
Description
Valeur à saisir
1
oui
l'administrateur  affiche une annotation non validee
une nouvelle annotation non valide
2
oui
l'administrateur affiche une annotation non traitée 
une nouvelle annotation non traitée
3
non
l'administrateur affiche des annotations qui  dépendent de UserID.
une nouvelle annotation de l’utilisateur identifié   

4.2.2 Points de contrôle
[Inscrivez les valeurs obtenues aux différents points de contrôles.]
Point de contrôle
Valeur observée
Valeur attendue
oui
l'administrateur sélectionne un fichier et l’ouvre
l’annotation  non valide est affiché


oui
l'administrateur clique sur suppression de l’annotation non valide.
la confirmation de la suppression de l’annotation non valide est affichée.
non
l’administrateur sélectionne l’annotation de l'user ID
le fichier annotateur.component.ts s’ouvre et on retrouve toute les entités et attributs  ajoutés.
