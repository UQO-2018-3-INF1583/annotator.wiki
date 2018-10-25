# I Tests unitaires

Attention: Les points de contrôle indiquent les endroits où vous devez comparer les résultats obtenus par vos tests et les valeurs attendues, représentant une exécution sans problèmes.

## 1. Fonctionnement général

### Test 1.1.a Accès à l’application

**Objectif** : Vérifier l'accès à l’application sur le Web.  
**Références**: 1.1  
**Technique**: En utilisant la commande curl.  
**Critère de succès**: Succès si la commande curl retourne le code HTML de l’application.  
**Considérations particulières**: La machine d’où est effectué le test doit avoir accès à internet.

#### Scénario de test 1.1.a

|Étape|Point de contrôle?|Action|Valeurs à saisir|Valeurs attendues|
|--- |--- |--- |--- |--- |
|1|Non|curl www.domaine.application|Identifiant et mot de passe valides.||
|2|Oui|L’utilisateur 2 se connecte également à l’application||Le code HTML de la page d’accueil de l’application|

### Test 1.2.a Accès concurrent

**Objectif** : L’application doit prendre en compte les différents problèmes d’accès concurrent.  
**Références**: 1.2  
**Technique**: En utilisant des mocks.  
**Critère de succès**: Deux utilisateurs peuvent utiliser simultanément l’application.  
**Considérations particulières**: Ne pas utiliser de vrais utilisateurs.

#### Scénario de test 1.2.a

|Étape|Point de contrôle?|Action|Valeurs à saisir|Valeurs attendues|
|--- |--- |--- |--- |--- |
|1|Non|L’utilisateur 1 se connecte à l’application|Identifiant et mot de passe valides.||
|2|Oui|L’utilisateur 2 se connecte également à l’application|Identifiant et mot de passe valides.|Confirmation que l'utilisateur 2 est connecté.|
|3|Non|L’utilisateur 1 sélectionne un projet|||
|4|Non|L’utilisateur 1 sélectionne le même projet|||
|5|Non|L’utilisateur 1 sélectionne un document à annoter|||
|6|Oui|L’utilisateur 2 sélectionne le même  document que l'utilisateur 1||L'application signale que le document est déjà utilisé.|

### Test 1.4.a Accès aux statistiques sur les documents annotés

**Objectif** : Vérifier l'accès aux statistiques sur les documents annotés.  
**Références**: 1.4  
**Technique**: En utilisant des mocks.  
**Critère de succès**: Affichage des statistiques.  
**Considérations particulières**: Ne pas utiliser de vrais utilisateurs.

#### Scénario de test 1.4.a

|Étape|Point de contrôle?|Action|Valeurs à saisir|Valeurs attendues|
|--- |--- |--- |--- |--- |
|1|Non|Un utilisateur lecteur  sélectionne un projet|L'identifiant de projet||
|2|Non|Le même utilisateur sélectionne un document de ce projet|L'identifiant de document||
|3|Oui|L’utilisateur clique sur le bouton statistiques||Page HTML avec les statistiques|

## 2. Administrateur du système

### Test 2.1.a Ajout d'un projet

**Objectif** : Vérifier s’il est possible pour un administrateur de système de créer un projet d’annotation.  
**Références**: 2.1, 7.6  
**Technique**: En utilisant des mocks.  
**Critère de succès**: Il est possible d’accéder au répertoire du projet d’annotation.  
**Considérations particulières**: N/A

#### Scénario de test 2.1.a

|Étape|Point de contrôle?|Action|Valeurs à saisir|Valeurs attendues|
|--- |--- |--- |--- |--- |
|1|Non|L'administrateur de système se connecte.|Identifiant et mot de passe valides de l'administrateur de système||
|2|Oui|Envoyer une demande de création de projet|Un nouveau identifiant de projet à créer;Nom de projet à créer;Identifiant d'administrateur de projet|Confirmation de création de projet|
|3|Non|Supprimer le projet|ID de projet||

### Test 2.1.b Ajout de plusieurs administrateurs de projet

**Objectif** : Vérifier l’ajout de plusieurs administrateurs de projet à un projet d’annotation.  
**Références**: 2.1, 7.6  
**Technique**: En utilisant des mocks.  
**Critère de succès**: L'ajout du deuxième administrateur doit échouer.  
**Considérations particulières**: N/A

#### Scénario de test 2.1.b

|Étape|Point de contrôle?|Action|Valeurs à saisir|Valeurs attendues|
|--- |--- |--- |--- |--- |
|1|Non|Créer un nouveau projet d'annotation|Nom de projet.||
|2|Non|Ajouter un administrateur de projet au projet|Identifiant de l'administrateur de projet||
|3|Oui|Ajouter un autre administrateur de projet au projet|Identifiant de l'administrateur de projet|L'ajout devrait échouer.|
|4|Non|Supprimer le projet|ID de projet||

### Test 2.1.3 Créer une nouvelle catégorie

**Objectif** : Vérifier qu'il est possible de créer une nouvelle catégorie.  
**Références**: 2.1.3  
**Technique**: N/A  
**Critère de succès**: La catégorie est créée et attribuable à une entité  
**Considérations particulières**: N/A

#### Scénario de test 2.1.3

|Étape|Point de contrôle?|Action|Valeurs à saisir|Valeurs attendues|
|--- |--- |--- |--- |--- |
|1|Oui|Se connecter comme utilisateur, entrer dans un projet||Vérification que l'option "Ajouter une catégorie" n'est pas présente|
|2|Oui|Se connecter comme administrateur, entrer dans un projet||Vérification que l'option "Ajouter une catégorie" est présente.|
|3|Non|Cliquer sur "Ajouter une catégorie"|||
|4|Non|Entrer une valeur pour le titre de la catégorie|"'%éàa||
|5|Non|Choisir une couleur|Rouge||
|6|Non|Cliquer sur Soumettre|||
|7|Oui|Cliquer sur "Gérer les catégories"||Le titre est "'%éàa. La couleur est rouge.|
|8|Oui|Aller modifier un texte, et créer une entité||La catégorie '%éàa. Est dans la liste de gauche.|
|9|Oui|Choisir la catégorie, et cliquer sur "Soumettre"||Le texte devient rouge.|

## 3. Administrateur de projet

### Test 3.3.a Création d’un utilisateur de type Annotateur

**Objectif** : Vérifier s’il est possible pour un administrateur de projet de créer un nouvel utilisateur de type Annotateur.  
**Références**: 3.3  
**Technique**: En utilisant des mocks.  
**Critère de succès**: Le nouvel annotateur se retrouve dans la liste des annotateurs du projet.  
**Considérations particulières**: Ne pas utiliser de vrais utilisateurs. L'utilisateur à ajouter a déjà un compte.

#### Scénario de test 3.3

|Étape|Point de contrôle?|Action|Valeurs à saisir|Valeurs attendues|
|--- |--- |--- |--- |--- |
|1|Non.|Un administrateur de projet se connecte au serveur|Identifiant et mot de passe valides||
|2|Oui|L'administrateur de projet envoie une demande d'ajout d'un annotateur au projet.|Identifiant et mot de passe valides de l'annotateur à ajouter et identifiant de projet|Confirmation que l'utilisateur est ajouté comme annotateur.|

## 4. Annotateur

### Test 4.1.1.a.2 Ajouter une annotation avec un type

**Objectif** : Vérifier si le type de l’annotation a été sauvegardé  
**Références**: 4.1.1  
**Technique**: Utilisant des mocks.  
**Critère de succès**: Le type a été bien sauvegardé.  
**Considérations particulières**: Existence du type

#### Scénario de test 4.1.1.a.2

|Étape|Point de contrôle?|Action|Valeurs à saisir|Valeurs attendues|
|--- |--- |--- |--- |--- |
|1|Oui|Sélectionner une annotation pour vérifier son type|Une annotation quelconque|Voir si l'annotation a un type|
|2|Oui|Vérifier si le type a été sauvegardé||Si oui retourner le type Sinon retourner : Aucun type.|

### Test 4.1.1.a.4 Sauvegarder une note

**Objectif** : Vérifier si la note est sauvegardée si elle existe.  
**Références**: 4.1.1  
**Technique**: Utilisant des mocks.  
**Critère de succès**: La note a été bien sauvegardée.  
**Considérations particulières**: Existence de la note

#### Scénario de test 4.1.1.a.4

|Étape|Point de contrôle?|Action|Valeurs à saisir|Valeurs attendues|
|--- |--- |--- |--- |--- |
|1|Oui|Cliquer sur le bouton de sauvegarde||Alerte: la note a été bien sauvegardée|
|2|Oui|Appuyer sur le bouton de sauvegarde même si la note n'existe pas||Alerte: désolé, la note n'existe pas donc elle ne peut pas être sauvegardée.|

### Test 4.1.2.a.2 Modifier le type de l'entité

**Objectif** : Vérifier si la modification du type est effectuée  
**Références**: 4.1.2  
**Technique**: Utilisant des mocks.  
**Critère de succès**: Le type de l’entité a bien été modifié  
**Considérations particulières**: Existence du type

#### Scénario de test 4.1.2.a.2

|Étape|Point de contrôle?|Action|Valeurs à saisir|Valeurs attendues|
|--- |--- |--- |--- |--- |
|1|Oui|Vérifier si l’entité a au moins un type||Si oui retourner les types Sinon retourner : Aucun type|
|2|Non|Choisir le type|||
|3|Oui|Appuyer sur "Modifier"|Entrer une nouvelle valeur||
|4|Oui|Appuyer sur Soumettre||Vérifier la nouvelle valeur du type|

### Test 4.1.2.a.3 Modifier un attribut de l'entité

**Objectif** : Vérifier si la modification d'un attribut est effectuée  
**Références**: 4.1.2  
**Technique**: Utilisant des mocks.  
**Critère de succès**: L'attribut a bien été modifié  
**Considérations particulières**: Existence de l'attribut

#### Scénario de test 4.1.2.a.3

|Étape|Point de contrôle?|Action|Valeurs à saisir|Valeurs attendues|
|--- |--- |--- |--- |--- |
|1|Oui|Vérifier si l’entité a au moins un attribut||Si oui retourner les attributs Sinon retourner : Aucun attribut|
|2|Non|Choisir l’attribut|||
|3|Oui|Appuyer sur "Modifier"|Entrer une nouvelle valeur||
|4|Oui|Appuyer sur Soumettre||Vérifier la nouvelle valeur de l'attribut|

### Test 4.1.2.b Déplacer l'entité

**Objectif** : Vérifier qu'il est possible de déplacer une entité  
**Références**: 4.1.2  
**Technique**: N/A  
**Critère de succès**: L'entité a bien été déplacée.  
**Considérations particulières**: Existence de l’entité à déplacée.

#### Scénario de test 4.1.2.b

|Étape|Point de contrôle?|Action|Valeurs à saisir|Valeurs attendues|
|--- |--- |--- |--- |--- |
|1|Oui|Sélectionner une entité en effectuant un double-click||Vérification que l'entité est bien sélectionnée|
|2|Oui|Appuyer sur "Move"||Vérification qu'on est entré dans le mode de move|
|3|Oui|Sélectionner une autre partie du texte||Vérification que l'on a bien sélectionné une nouvelle partie du texte. La couleur est bien présente.|
|4|Non|Valider|||
|5|Oui|Recharger le document annoté||Le but est de vérifier la modification de la base de données|

### Test 4.1.2.c Fragmenter l'entité

**Objectif** : Vérifier qu'il est possible de fragmenter une entité  
**Références**: 4.1.2  
**Technique**: En utilisant des mocks.  
**Critère de succès**: L'entité a bien été fragmenté.  
**Considérations particulières**: Existence de l’entité à fragmenté.

#### Scénario de test 4.1.2

|Étape|Point de contrôle?|Action|Valeurs à saisir|Valeurs attendues|
|--- |--- |--- |--- |--- |
|1|Non|Sélectionner une entité en effectuant un double-click||Vérification que l'entité est bien sélectionnée|
|2|Oui|Appuyer sur "Add Frag"||Vérification qu'on est entré dans le mode fragmentation|
|3|Oui|Sélectionner le nouveau fragment du texte||Vérification que l'entité est bien fragmentée. La couleur est bien présente.|
|4|Oui|Recharger le document annoté||L'événement est ajouté au mot ou à la phrase. La couleur est ajoutée. Le but est de vérifier la modification de la base de données|

### Test 4.1.3 Supprimer une annotation

**Objectif** : Vérifier que la suppression d'une annotation s'effectue correctement.  
**Références**: 4.1.3  
**Technique**: En utilisant des mocks.  
**Critère de succès**: L'annotation a bien été supprimée.  
**Considérations particulières**: N/A

#### Scénario de test 4.1.3

|Étape|Point de contrôle?|Action|Valeurs à saisir|Valeurs attendues|
|--- |--- |--- |--- |--- |
|1|Non|Créer une annotation sur une sélection de texte||Annotation créée sur la sélection de texte|
|2|Oui|Sélectionner l'annotation et la supprimer||L'annotation est retirée du mot ou de la phrase. La couleur est retirée.|
|3|Oui|Recharger le document annoté||L'annotation est retirée du mot ou de la phrase. La couleur est retirée. Le but est de vérifier la modification de la base de données|

## 5. Historique
#### _Test 5.1 Accès aux historiques sur les documents annotés._

<table>
<tr>
<td>Objectif:</td>
<td>Vérifier l'accès aux historique sur les documents annotés.</td>
</tr>
<tr>
<td>Références:</td>
<td>6.1</td>
</tr>
<tr>
<td>Technique:</td>
<td>En utilisant des mocks.</td>
</tr>
<tr>
<td>Critère de succès:</td>
<td>Affichage des historiques.</td>
</tr>
<tr>
<td>Considérations particulières:</td>
<td>Ne pas utiliser de vrais utilisateurs.</td>
</tr>
</table>

##### Scénario de test

<table>
<tr>
<th>Étape</th>
<th>Point de contrôle?</th>
<th>Action</th>
<th>Valeurs à saisir</th>
<th>Valeurs attendues</th>
</tr>
<tr>
<td> 1 </td>
<td> Non</td>
<td>Un utilisateur lecteur  sélectionne un projet</td>
<td>L'identifiant de projet</td>
<td></td>
</tr>
<tr>
<td>2</td>
<td> Non</td>
<td>Le même utilisateur sélectionne un document de ce projet</td>
<td>L'identifiant de document</td>
<td></td>
</tr>
<tr>
<td>3</td>
<td>Oui</td>
<td>L’utilisateur clique sur le bouton historique</td>
<td></td>
<td>Page HTML avec l'historique</td>
</tr>
</table>

##### Test 5.2 Audit.
<table>
<tr>
<td>Objectif:</td>
<td>Vérifier l'accès aux historiques pour chaque texte annotés.</td>
</tr>
<tr>
<td>Références:</td>
<td>6.2</td>
</tr>
<tr>
<td>Technique:</td>
<td>En utilisant des mocks.</td>
</tr>
<tr>
<td>Critère de succès:</td>
<td>Affichage des historiques.</td>
</tr>
<tr>
<td>Considérations particulières:</td>
<td>Ne pas utiliser de vrais utilisateurs.</td>
</tr>
</table>

## 6. Sécurité

### 6.1. Connexion et authentification

##### Test 6.1.1.a Connexion au serveur_

<table>
<tr>
<td>Objectif:</td>
<td>Tester le mécanisme d’authentification des utilisateurs avec données valides.</td>
</tr>
<tr>
<td>Références:</td>
<td>6.1.1</td>
</tr>
<tr>
<td>Technique:</td>
<td>En utilisant des mocks.</td>
</tr>
<tr>
<td>Critère de succès:</td>
<td>Connexion établie</td>
</tr>
<tr>
<td>Considérations particulières:</td>
<td>Ne pas utiliser de vrais utilisateurs.</td>
</tr>
</table>

##### Scénario de test

<table>
<tr>
<th>Étape</th>
<th>Point de contrôle?</th>
<th>Action</th>
<th>Valeurs à saisir</th>
<th>Valeurs attendues</th>
</tr>
<tr>
<td> 1 </td>
<td> Oui </td>
<td>Initier la connexion au serveur</td>
<td></td>
<td></td>
</tr>
<tr>
<td> 2 </td>
<td> Oui </td>
<td> Authentifier l'utilisateur</td>
<td> Identifiant et mot de passe valides.</td>
<td>Confirmation que l'utilisateur est connecté.</td>
</tr>
<tr>
<td> 3 </td>
<td> Oui </td>
<td> Fermer la session </td>
<td></td>
<td>Confirmation que l'utilisateur est disconnecté.</td>
</tr>
</table>

## 6. Sécurité

### 6.1. Connexion et authentification

#### Test 6.1.1.a Connexion au serveur

**Objectif** : Tester le mécanisme d’authentification des utilisateurs avec données valides.  
**Références**: 6.1.1  
**Technique**: En utilisant des mocks.  
**Critère de succès**: Connexion établie  
**Considérations particulières**: Ne pas utiliser de vrais utilisateurs.

##### Scénario de test 6.1.1.a

|Étape|Point de contrôle?|Action|Valeurs à saisir|Valeurs attendues|
|--- |--- |--- |--- |--- |
|1|Oui|Initier la connexion au serveur|||
|2|Oui|Authentifier l'utilisateur|Identifiant et mot de passe valides.|Confirmation que l'utilisateur est connecté.|
|3|Oui|Fermer la session||Confirmation que l'utilisateur est disconnecté.|

#### Test 6.1.1.b Connexion au serveur

**Objectif** : Tester le mécanisme d’authentification des utilisateurs avec données invalides.  
**Références**: 6.1.1  
**Technique**: En utilisant des mocks.  
**Critère de succès**: Connexion refusée.  
**Considérations particulières**: Ne pas utiliser de vrais utilisateurs.

##### Scénarios de test 6.1.1.b

|Étape|Point de contrôle?|Action|Valeurs à saisir|Valeurs attendues|
|--- |--- |--- |--- |--- |
|1|Oui|Initier la connexion au serveur|||
|2|Oui|Authentifier l'utilisateur|Identifiant ou mot de passe invalide.|Confirmation que l'utilisateur n'a pas été connecté.|

#### Test 6.1.2.a Restauration du mot de passe

**Objectif** : Vérifier s’il est possible pour un utilisateur de restaurer son mot de passe en cas de perte.  
**Références**: 6.1.2  
**Technique**: En utilisant des mocks.  
**Critère de succès**: L’utilisateur a reçu le courriel contenant le lien de réinitialisation du mot de passe à l’adresse spécifiée. L’utilisateur parvient à se connecter avec son nouveau mot de passe une fois celui-ci réinitialisé; il est redirigé sur la page d’accueil du programme, avec son nom d’utilisateur visible  
**Considérations particulières**: Ne pas utiliser de vrais utilisateurs. L’utilisateur (peu importe le type) doit posséder un compte actif.

##### Scénario de test 6.1.2.a

|Étape|Point de contrôle?|Action|Valeurs à saisir|Valeurs attendues|
|--- |--- |--- |--- |--- |
|1|Oui|Sélectionner l’option pour restaurer le mot de passe||Affichage du formulaire de restauration de mot passe|
|2|Oui|Entrer l'adresse courriel et envoyer le formulaire|L'adresse courriel de l'utilisateur|Réception d'un courriel contenant un lien pour réinitialiser le mot de passe envoyé à l’adresse courriel entrée|
|3|Oui|Sélectionner le formulaire indiqué dans le courriel||Affichage du formulaire de saisie de mot passe|
|4|Oui|Entrer le mot de passe et envoyer le formulaire|Le nouveau mot de passe|Affichage de la page bienvenue de l'application.|
