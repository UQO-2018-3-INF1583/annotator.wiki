<!--
I Tests unitaires

II Tests de performance
-->

# I Tests unitaires

Attention: Les points de contrôle indiquent les endroits où vous devez comparer les résultats obtenus par vos tests et les valeurs attendues, représentant une exécution sans problèmes.

## 1. Fonctionnement général

#### _Test 1.1.a Accès à l’application._

<table>
<tr>
<td>Objectif:</td>
<td>Vérifier l'accès à l’application sur le Web.</td>
</tr>
<tr>
<td>Références:</td>
<td>1.1</td>
</tr>
<tr>
<td>Technique:</td>
<td>En utilisant la commande curl.</td>
</tr>
<tr>
<td>Critère de succès:</td>
<td>Succès si la commande curl retourne le code HTML de l’application.</td>
</tr>
<tr>
<td>Considérations particulières:</td>
<td>La machine d’où est effectué le test doit avoir accès à internet.</td>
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
<td>curl www.domaine.application</td>
<td>Identifiant et mot de passe valides.</td>
<td></td>
</tr>
<tr>
<td> 2 </td>
<td> Oui </td>
<td>L’utilisateur 2 se connecte également à l’application</td>
<td></td>
<td>Le code HTML de la page d’accueil de l’application</td>
</tr>
</table>

#### _Test 1.2.a Accès concurrent._

<table>
<tr>
<td>Objectif:</td>
<td>L’application doit prendre en compte les différents problèmes d’accès concurrent.</td>
</tr>
<tr>
<td>Références:</td>
<td>1.2</td>
</tr>
<tr>
<td>Technique:</td>
<td>En utilisant des mocks.</td>
</tr>
<tr>
<td>Critère de succès:</td>
<td>Deux utilisateurs peuvent utiliser simultanément l’application.</td>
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
<td>L’utilisateur 1 se connecte à l’application</td>
<td>Identifiant et mot de passe valides.</td>
<td></td>
</tr>
<tr>
<td> 2 </td>
<td> Oui </td>
<td>L’utilisateur 2 se connecte également à l’application</td>
<td> Identifiant et mot de passe valides.</td>
<td>Confirmation que l'utilisateur 2 est connecté.</td>
</tr>
<tr>
<td> 3 </td>
<td> Non</td>
<td>L’utilisateur 1 sélectionne un projet</td>
<td></td>
<td></td>
</tr>
<tr>
<td> 4 </td>
<td> Non</td>
<td>L’utilisateur 1 sélectionne le même projet</td>
<td></td>
<td></td>
</tr>
<tr>
<td> 5 </td>
<td> Non</td>
<td>L’utilisateur 1 sélectionne un document à annoter</td>
<td></td>
<td></td>
</tr>
<tr>
<td> 6 </td>
<td> Oui</td>
<td>L’utilisateur 2 sélectionne le même  document que l'utilisateur 1</td>
<td></td>
<td>L'application signale que le document est déjà utilisé.</td>
</tr>
</table>

#### _Test 1.4.a Accès aux statistiques sur les documents annotés._

<table>
<tr>
<td>Objectif:</td>
<td>Vérifier l'accès aux statistiques sur les documents annotés.</td>
</tr>
<tr>
<td>Références:</td>
<td>1.4</td>
</tr>
<tr>
<td>Technique:</td>
<td>En utilisant des mocks.</td>
</tr>
<tr>
<td>Critère de succès:</td>
<td>Affichage des statistiques.</td>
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
<td>L’utilisateur clique sur le bouton statistiques</td>
<td></td>
<td>Page HTML avec les statistiques</td>
</tr>
</table>

## 2. Administrateur du système

#### _Test 2.1.a Ajout d'un projet._

<table>
<tr>
<td>Objectif:</td>
<td>Vérifier s’il est possible pour un administrateur
de système de créer un projet d’annotation.</td>
</tr>
<tr>
<td>Références:</td>
<td>2.1, 7.6</td>
</tr>
<tr>
<td>Technique:</td>
<td>En utilisant des mocks.</td>
</tr>
<tr>
<td>Critère de succès:</td>
<td>Il est possible d’accéder au répertoire du projet
d’annotation.</td>
</tr>
<tr>
<td>Considérations particulières:</td>
<td></td>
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
<td>L'administrateur de système se connecte.</td>
<td>Identifiant et mot de passe valides de l'administrateur de système</td>
<td></td>
</tr>
<tr>
<td> 2 </td>
<td>Oui</td>
<td>Envoyer une demande de création de projet</td>
<td>Un nouveau identifiant de projet à créer;<br/>
    Nom de projet à créer;<br/>
    Identifiant d'administrateur de projet
</td>
<td>Confirmation de création de projet</td>
</tr>
<tr>
<td>3</td>
<td>Non</td>
<td>Supprimer le projet</td>
<td>ID de projet</td>
<td></td>
</tr>
</table>

#### _Test 2.1.b Ajout de plusieurs administrateurs de projet._

<table>
<tr>
<td>Objectif:</td>
<td>Vérifier l’ajout de plusieurs administrateurs de projet à un projet d’annotation.</td>
</tr>
<tr>
<td>Références:</td>
<td>2.1, 7.6</td>
</tr>
<tr>
<td>Technique:</td>
<td>En utilisant des mocks.</td>
</tr>
<tr>
<td>Critère de succès:</td>
<td>L'ajout du deuxième administrateur doit échouer.</td>
</tr>
<tr>
<td>Considérations particulières:</td>
<td></td>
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
<td>Créer un nouveau projet d'annotation</td>
<td>Nom de projet.</td>
<td></td>
</tr>
<tr>
<td> 2 </td>
<td> Non</td>
<td>Ajouter un administrateur de projet au projet</td>
<td>Identifiant de l'administrateur de projet</td>
<td></td>
</tr>
<tr>
<td> 3 </td>
<td> Oui </td>
<td>Ajouter un autre administrateur de projet au projet</td>
<td>Identifiant de l'administrateur de projet</td>
<td>L'ajout devrait échouer.</td>
</tr>
<tr>
<td> 4 </td>
<td> Non</td>
<td>Supprimer le projet</td>
<td>ID de projet</td>
<td></td>
</tr>
</table>

#### _Test 2.1.3 Créer une nouvelle catégorie._

<table>
  <tr>
    <th>Objectif:</th>
    <th>Vérifier qu'il est possible de créer une nouvelle catégorie.</th>
  </tr>
  <tr>
    <td>Références:</td>
    <td>2.1.3</td>
  </tr>
  <tr>
    <td>Technique:</td>
    <td></td>
  </tr>
  <tr>
    <td>Critère de succès:</td>
    <td>La catégorie est créée et attribuable à une entité</td>
  </tr>
  <tr>
    <td>Considérations particulières</td>
    <td></td>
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
    <td>Se connecter comme utilisateur, entrer dans un projet</td>
    <td></td>
    <td>Vérification que l'option "Ajouter une catégorie" n'est pas présente</td>
  </tr>
  <tr>
    <td> 2 </td>
    <td> Oui</td>
    <td>Se connecter comme administrateur, entrer dans un projet</td>
    <td></td>
    <td>Vérification que l'option "Ajouter une catégorie" est présente.</td>
  </tr>
  <tr>
    <td> 3 </td>
    <td> Non </td>
    <td>Cliquer sur "Ajouter une catégorie"</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td> 4 </td>
    <td> Non</td>
    <td>Entrer une valeur pour le titre de la catégorie</td>
    <td>"'%éàa</td>
    <td></td>
  </tr>
  <tr>
    <td> 5 </td>
    <td> Non</td>
    <td>Choisir une couleur</td>
    <td>Rouge</td>
    <td></td>
  </tr>
  <tr>
    <td> 5 </td>
    <td> Non</td>
    <td>Choisir une couleur</td>
    <td>Rouge</td>
    <td></td>
  </tr>
  <tr>
    <td> 6 </td>
    <td> Non</td>
    <td>Cliquer sur Soumettre</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td> 7 </td>
    <td> Oui</td>
    <td>Cliquer sur "Gérer les catégories"</td>
    <td></td>
    <td>Le titre est "'%éàa. La couleur est rouge.</td>
  </tr>
  <tr>
    <td> 8 </td>
    <td> Oui</td>
    <td>Aller modifier un texte, et créer une entité</td>
    <td></td>
    <td>La catégorie '%éàa. Est dans la liste de gauche.</td>
  </tr>
  <tr>
    <td> 9 </td>
    <td> Oui</td>
    <td>Choisir la catégorie, et cliquer sur "Soumettre"</td>
    <td></td>
    <td>Le texte devient rouge.</td>
  </tr>
</table>

## 3. Administrateur de projet

#### _Test 3.3.a Création d’un utilisateur de type Annotateur_

<table>
<tr>
<td>Objectif:</td>
<td>Vérifier s’il est possible pour un administrateur de projet
de créer un nouvel utilisateur de type Annotateur.</td>
</tr>
<tr>
<td>Références:</td>
<td>3.3</td>
</tr>
<tr>
<td>Technique:</td>
<td>En utilisant des mocks.</td>
</tr>
<tr>
<td>Critère de succès:</td>
<td>Le nouvel annotateur se retrouve dans la liste des annotateurs du projet.</td>
</tr>
<tr>
<td>Considérations particulières:</td>
<td>Ne pas utiliser de vrais utilisateurs.<br/>
L'utilisateur à ajouter a déjà un compte.
</td>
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
<td>Non.</td>
<td>Un administrateur de projet se connecte au serveur</td>
<td>Identifiant et mot de passe valides</td>
<td></td>
</tr>
<tr>
<td> 2 </td>
<td>Oui</td>
<td>L'administrateur de projet envoie une demande d'ajout d'un
    annotateur au projet.</td>
<td>Identifiant et mot de passe valides de l'annotateur à ajouter<br/>
    Identifiant de projet
</td>
<td>Confirmation que l'utilisateur est ajouté comme annotateur.</td>
</tr>
</table>

## 4. Annotateur

#### _Test 4.1.1.a.2 Ajouter une annotation avec un type._

<table>
  <tr>
    <th>Objectif:</th>
    <th>Vérifier si le type de l’annotation a été sauvegardé</th>
  </tr>
  <tr>
    <td>Références:</td>
    <td>4.1.1</td>
  </tr>
  <tr>
    <td>Technique:</td>
    <td>Utilisant des mocks.</td>
  </tr>
  <tr>
    <td>Critère de succès:</td>
    <td>Le type a été bien sauvegardé.</td>
  </tr>
  <tr>
    <td>Considérations particulières</td>
    <td>Existence du type</td>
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
    <td>Sélectionner une annotation pour vérifier son type</td>
    <td>Une annotation quelconque</td>
    <td>Voir si l'annotation a un type</td>
  </tr>
  <tr>
    <td> 2 </td>
    <td> Oui</td>
    <td>Vérifier si le type a été sauvegardé</td>
    <td></td>
    <td>Si oui retourner le type Sinon retourner : Aucun type.</td>
  </tr>
</table>

#### _Test 4.1.1.a.4 Sauvegarder une note._

<table>
  <tr>
    <th>Objectif:</th>
    <th>Vérifier si la note est sauvegardée si elle existe.</th>
  </tr>
  <tr>
    <td>Références:</td>
    <td>4.1.1</td>
  </tr>
  <tr>
    <td>Technique:</td>
    <td>Utilisant des mocks.</td>
  </tr>
  <tr>
    <td>Critère de succès:</td>
    <td>La note a été bien sauvegardée.</td>
  </tr>
  <tr>
    <td>Considérations particulières</td>
    <td>Existence de la note</td>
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
    <td>Cliquer sur le bouton de sauvegarde</td>
    <td></td>
    <td>Alerte: la note a été bien sauvegardée</td>
  </tr>
  <tr>
    <td> 2 </td>
    <td> Oui</td>
    <td>Appuyer sur le bouton de sauvegarde même si la note n'existe pas</td>
    <td></td>
    <td>Alerte: désolé, la note n'existe pas donc elle ne peut pas être sauvegardée.</td>
  </tr>
</table>

#### _Test 4.1.2.a.2 Modifier le type de l'entité._

<table>
  <tr>
    <th>Objectif:</th>
    <th>Vérifier si la modification du type est effectuée</th>
  </tr>
  <tr>
    <td>Références:</td>
    <td>4.1.2</td>
  </tr>
  <tr>
    <td>Technique:</td>
    <td>Utilisant des mocks.</td>
  </tr>
  <tr>
    <td>Critère de succès:</td>
    <td>Le type de l’entité a bien été modifié</td>
  </tr>
  <tr>
    <td>Considérations particulières</td>
    <td>Existence du type</td>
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
    <td>Vérifier si l’entité a au moins un type</td>
    <td></td>
    <td>Si oui retourner les types Sinon retourner : Aucun type</td>
  </tr>
  <tr>
    <td> 2 </td>
    <td> Non</td>
    <td>Choisir le type</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td> 3 </td>
    <td> Oui</td>
    <td>Appuyer sur "Modifier"</td>
    <td>Entrer une nouvelle valeur</td>
    <td></td>
  </tr>
  <tr>
    <td> 4 </td>
    <td> Oui</td>
    <td>Appuyer sur Soumettre</td>
    <td></td>
    <td>Vérifier la nouvelle valeur du type</td>
  </tr>
</table>

#### _Test 4.1.2.a.3 Modifier un attribut de l'entité._

<table>
  <tr>
    <th>Objectif:</th>
    <th>Vérifier si la modification d'un attribut est effectuée</th>
  </tr>
  <tr>
    <td>Références:</td>
    <td>4.1.2</td>
  </tr>
  <tr>
    <td>Technique:</td>
    <td>Utilisant des mocks.</td>
  </tr>
  <tr>
    <td>Critère de succès:</td>
    <td>L'attribut a bien été modifié</td>
  </tr>
  <tr>
    <td>Considérations particulières</td>
    <td>Existence de l'attribut</td>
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
    <td>Vérifier si l’entité a au moins un attribut</td>
    <td></td>
    <td>Si oui retourner les attributs Sinon retourner : Aucun attribut</td>
  </tr>
  <tr>
    <td> 2 </td>
    <td> Non</td>
    <td>Choisir l’attribut</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td> 3 </td>
    <td> Oui</td>
    <td>Appuyer sur "Modifier"</td>
    <td>Entrer une nouvelle valeur</td>
    <td></td>
  </tr>
  <tr>
    <td> 4 </td>
    <td> Oui</td>
    <td>Appuyer sur Soumettre</td>
    <td></td>
    <td>Vérifier la nouvelle valeur de l'attribut</td>
  </tr>
</table>

#### _Test 4.1.2.b Déplacer l'entité._

<table>
  <tr>
    <th>Objectif:</th>
    <th>Vérifier qu'il est possible de déplacer une entité</th>
  </tr>
  <tr>
    <td>Références:</td>
    <td>4.1.2</td>
  </tr>
  <tr>
    <td>Technique:</td>
    <td></td>
  </tr>
  <tr>
    <td>Critère de succès:</td>
    <td>L'entité a bien été déplacée.</td>
  </tr>
  <tr>
    <td>Considérations particulières</td>
    <td>Existence de l’entité à déplacée.</td>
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
    <td>Sélectionner une entité en effectuant un double-click</td>
    <td></td>
    <td>Vérification que l'entité est bien sélectionnée</td>
  </tr>
  <tr>
    <td> 2 </td>
    <td> Oui</td>
    <td>Appuyer sur "Move"</td>
    <td></td>
    <td>Vérification qu'on est entré dans le mode de move</td>
  </tr>
  <tr>
    <td> 3 </td>
    <td> Oui</td>
    <td>Sélectionner une autre partie du texte</td>
    <td></td>
    <td>Vérification que l'on a bien sélectionné une nouvelle partie du texte. La couleur est bien présente.</td>
  </tr>
  <tr>
    <td> 4 </td>
    <td> Non</td>
    <td>Valider</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td> 5 </td>
    <td> Oui</td>
    <td>Recharger le document annoté</td>
    <td></td>
    <td>Le but est de vérifier la modification de la base de données</td>
  </tr>
</table>

#### _Test 4.1.2.c Fragmenter l'entité._

<table>
  <tr>
    <th>Objectif:</th>
    <th>Vérifier qu'il est possible de fragmenter une entité</th>
  </tr>
  <tr>
    <td>Références:</td>
    <td>4.1.2</td>
  </tr>
  <tr>
    <td>Technique:</td>
    <td>En utilisant des mocks.</td>
  </tr>
  <tr>
    <td>Critère de succès:</td>
    <td>L'entité a bien été fragmenté.</td>
  </tr>
  <tr>
    <td>Considérations particulières</td>
    <td>Existence de l’entité à fragmenté.</td>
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
    <td> Non </td>
    <td>Sélectionner une entité en effectuant un double-click</td>
    <td></td>
    <td>Vérification que l'entité est bien sélectionnée</td>
  </tr>
  <tr>
    <td> 2 </td>
    <td> Oui</td>
    <td>Appuyer sur "Add Frag"</td>
    <td></td>
    <td>Vérification qu'on est entré dans le mode fragmentation</td>
  </tr>
  <tr>
    <td> 3 </td>
    <td> Oui</td>
    <td>Sélectionner le nouveau fragment du texte</td>
    <td></td>
    <td>Vérification que l'entité est bien fragmentée. La couleur est bien présente.</td>
  </tr>
  <tr>
    <td> 4 </td>
    <td> Oui</td>
    <td>Recharger le document annoté</td>
    <td></td>
    <td>L'événement est ajouté au mot ou à la phrase. La couleur est ajoutée. Le but est de vérifier la modification de la base de données</td>
  </tr>
</table>

#### _Test 4.1.3 Supprimer une annotation._

<table>
  <tr>
    <th>Objectif:</th>
    <th>Vérifier que la suppression d'une annotation s'effectue correctement.</th>
  </tr>
  <tr>
    <td>Références:</td>
    <td>4.1.3</td>
  </tr>
  <tr>
    <td>Technique:</td>
    <td>En utilisant des mocks.</td>
  </tr>
  <tr>
    <td>Critère de succès:</td>
    <td>L'annotation a bien été supprimée.</td>
  </tr>
  <tr>
    <td>Considérations particulières</td>
    <td></td>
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
    <td> Non </td>
    <td>Créer une annotation sur une sélection de texte</td>
    <td></td>
    <td>Annotation créée sur la sélection de texte</td>
  </tr>
  <tr>
    <td> 2 </td>
    <td> Oui</td>
    <td>Sélectionner l'annotation et la supprimer</td>
    <td></td>
    <td>L'annotation est retirée du mot ou de la phrase. La couleur est retirée.</td>
  </tr>
  <tr>
    <td> 3 </td>
    <td> Oui</td>
    <td>Recharger le document annoté</td>
    <td></td>
    <td>L'annotation est retirée du mot ou de la phrase. La couleur est retirée. Le but est de vérifier la modification de la base de données</td>
  </tr>
</table>

## 5. Lecteur

## 6. Sécurité

### 6.1. Connexion et authentification

#### _Test 6.1.1.a Connexion au serveur_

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

#### _Test 6.1.1.b Connexion au serveur_

<table>
<tr>
<td>Objectif:</td>
<td>Tester le mécanisme d’authentification des utilisateurs avec données invalides.</td>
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
<td>Connexion refusée.</td>
</tr>
<tr>
<td>Considérations particulières:</td>
<td>Ne pas utiliser de vrais utilisateurs.</td>
</tr>
</table>

##### Scénarios de test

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
<td> Identifiant ou mot de passe invalide.</td>
<td>Confirmation que l'utilisateur n'a pas été connecté.</td>
</tr>
</table>

#### _Test 6.1.2.a Restauration du mot de passe_

<table>
<tr>
<td>Objectif:</td>
<td>Vérifier s’il est possible pour un utilisateur de
restaurer son mot de passe en cas de perte.</td>
</tr>
<tr>
<td>Références:</td>
<td>6.1.2</td>
</tr>
<tr>
<td>Technique:</td>
<td>En utilisant des mocks.</td>
</tr>
<tr>
<td>Critère de succès:</td>
<td>1. L’utilisateur a reçu le courriel contenant le lien de
réinitialisation du mot de passe à l’adresse spécifiée.<br/>
2. L’utilisateur parvient à se connecter avec son nouveau
mot de passe une fois celui-ci réinitialisé; il est redirigé sur
la page d’accueil du programme, avec son nom
d’utilisateur visible</td>
</tr>
<tr>
<td>Considérations particulières:</td>
<td>Ne pas utiliser de vrais utilisateurs.<br/>
L’utilisateur (peu importe le type) doit posséder un compte actif.
</td>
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
<td>Sélectionner l’option pour restaurer le mot de passe</td>
<td></td>
<td>Affichage du formulaire de restauration de mot
passe</td>
</tr>
<tr>
<td> 2 </td>
<td> Oui </td>
<td>Entrer l'adresse courriel et envoyer le formulaire</td>
<td>L'adresse courriel de l'utilisateur</td>
<td>Réception d'un courriel contenant un lien pour réinitialiser le mot de
passe envoyé à l’adresse courriel entrée</td>
</tr>
<tr>
<td> 3 </td>
<td> Oui </td>
<td>Sélectionner le formulaire indiqué dans le courriel</td>
<td></td>
<td>Affichage du formulaire de saisie de mot passe</td>
</tr>
<tr>
<td> 4 </td>
<td> Oui </td>
<td>Entrer le mot de passe et envoyer le formulaire</td>
<td>Le nouveau mot de passe</td>
<td>Affichage de la page bienvenue de l'application.</td>
</tr>
</table>

# II Tests de performance

<!--

| | |
|Objectif|Le système doit permettre à un utilisateur de créer un compte utilisateur avec des privilèges selon les rôles.|
|Référence au cahier des charges|SP[2.1]|
|Technique|Cliquer sur le bouton d’inscription.|
|Obtenir les privilèges d’utilisations.|
|Critère de succès|1-L’utilisateur est inscrit; 2-L’utilisateur a le rôle de lecteur lors de l’inscription; 3-Le gestionnaire du projet peut lui donner les privilèges selon les rôles.|
|Considérations particulières|1- Un utilisateur a été enregistré. 2-L’utilisateur a un nouveau rôle.|
|Nom|Josaphat Mayuba|
| | |
| | |
|Objectif|L’application doit permettre à un utilisateur de se connecter grâce à son compte d’utilisateur et un mot de passe.|
|Référence au cahier des charges|SP[2.2]|
|Technique|Se connecter|
|Critère de succès|L’utilisateur s’est bien connecté et a droit à ses privilèges.|
|Considérations particulières|1- L’utilisateur doit entrer son compte et son mot de passe; 2- L’utilisateur doit cliquer sur le bouton de connexion|
|Nom|Josaphat Mayuba|
| | |
| | |
|Objectif|L’administrateur de projet doit pouvoir définir le corpus à annoter (téléverser des documents)|
|Référence au cahier des charges|SP[3.1]|
|Technique|On téléverse un document et on vérifie qu’il est bien présent dans l’application|
|Critère de succès|Après avoir téléverser le document et attendus le temps de téléversement, on vérifie la présence du texte dans le corpus|
|Considérations particulières|Il faut être connecté à l’application en tant qu’administrateur de projet|
|Nom|Damien Montmoulinex|
| | |
| | |
|Objectif|Un administrateur de projet doit pouvoir téléverser des fichiers de type texte (.txt) qui eux seront convertis en fichier de type xml.|
|Référence au cahier des charges|SP[3.2]|
|Technique|Téléverser un fichier texte d’une machine locale dans l’annotator à partir de l’interface de gestion de corpus.|
|Critère de succès|1-L’administrateur de projet a accédé à son projet; 2-L’administrateur de projet a accédé à l’interface de gestion de corpus; 3-L’administrateur de projet a téléversé un fichier texte dans son projet pour en créer un nouveau corpus;4-Un lecteur ou l’administrateur de projet peut accéder au nouveau corpus en format .xml.|
|Considérations particulières|Au moins un administrateur de projet et un projet doivent avoir été créés. Aussi, l’administrateur de projet doit avoir été assigné au projet. Un fichier texte doit être disponible sur l’ordinateur local de l’administrateur de projet.|
|Nom|Etienne Rossignol|
| | |
| | |
|Objectif|L’administrateur de projet doit pouvoir définir les catégories du corpus.|
|Référence au cahier des charges|SP[3.3]|
|Technique|Ajouter ou supprimer des catégories dans le corpus à partir de l’interface de l’administrateur de corpus.|
|Critère de succès|Après avoir ajouté ou supprimé une ou des catégories, vérifier les modifications dans l’interface de manipulation des données.|
|Considérations particulières|L’administrateur de projet doit être connecté et être dans le corpus voulu.|
|Nom|Etienne Rossignol|
| | |
| | |
|Objectif|Sélectionner un fichier a annoté|
|Référence au cahier des charges|SP[4.1]|
|Technique|Un annotateur se connecte à son compte et sélectionne un fichier texte afin de l’afficher|
|Critère de succès|Le fichier texte s’est affiché|
|Considérations particulières|1- L’utilisateur est connecté en tant que annotateur; 2- L’annotateur doit avoir accès au projet et au dossier a annoté; 2- L’annotateur a été ajouté au projet par un administrateur de projet (il a aussi reçu des privilèges)|
|Nom|Wisdom|
| | |
| | |
|Objectif|Ajouter ou supprimer une annotation|
|Référence au cahier des charges|SP[4.4]|
|Technique|Un annotateur se connecte à son compte et sélectionne un fichier qu’il modifiera (annotation)|
|Critère de succès|L’utilisateur a pu faire des modifications sur l’annotation du texte|
|Considérations particulières|1- L’utilisateur est connecté en tant que annotateur; 2-l’annotateur doit avoir accès au projet et au dossier a annoté; 3- L’annotateur a été ajouté au projet par un administrateur de projet (il a aussi reçu des privilèges)|
|Nom|Wisdom|
| | |
| | |
|Objectif|Un lecteur doit pouvoir visualiser les différentes annotations d’un corpus de texte et les catégories qui en découlent.|
|Référence au cahier des charges|SP[5.1]|
|Technique|Exécuter le scénario de test (4.5.1) du début à la fin|
|Critère de succès|1-L’utilisateur a accédé à un corpus; 2-l’utilisateur a accédé à un texte en particulier; 3-l’utilisateur a visualisé les annotations et leurs catégories respectives; 4- toutes les anomalies identifiées ont été enregistrées.|
|Considérations particulières|1- Au moins un corpus contenant un texte annoté a été enregistré; 2- l’utilisateur est connecté au site public à partir du web.|
|Nom|Mélanie Bélisle-Leclerc|
| | |
| | |
|Objectif|Un lecteur doit pouvoir télécharger un corpus - c’est-à-dire un fichier contenant tous les textes annotés du corpus (projet) cible - sur une machine locale.|
|Référence au cahier des charges|SP[5.2]|
|Technique|Télécharger un corpus sur une machine locale à partir de l’interface Projet.|
|Critère de succès|Le fichier téléchargé est disponible sur la machine locale.|
|Considérations particulières|1- Il faut être connecté à l’application en tant que lecteur; 2- au moins un corpus contenant un texte annoté est enregistré dans l’application.|
|Nom|Mélanie Bélisle-Leclerc|
| | |
| | |
|Objectif|L’application doit protéger et conserver les projets|
|Référence au cahier des charges|SP [6.2]|
|Technique|Avec un projet fictif, on essaie d’y accéder avec un compte non-autorisé et vérifie si l’application garde le projet après un premier travail|
|Critère de succès|L’application retourne un message de validation ou de refus d'accès selon le cas|
|Considérations particulières|Seul l’administrateur du système a un accès illimité, mais ses actions sur le système est traçable.|
|Nom|Abdias Jean Pierre|
| | |
| | |
|Objectif|L’application doit pouvoir refuser tout accès aux non-membres et donner les droits et privilèges appropriés selon l’utilisateur|
|Référence au cahier des charges|SP[2.6.1]|
|Technique|Avec deux comptes ayant des privilèges différents, tester les limites de chacun des comptes.|  
|Critère de succès|L’application doit permet d’avoir le menu correspondant à l’utilisateur|
|Considérations particulières|Il faut que ces deux comptes ne soient pas des comptes d’administrateur du système|
|Nom|Abdias Jean Pierre|

### 3.1.2  Tests de performance
Les tests de performance ne sont pas détaillés à cette étape de la planification.  Ceux-ci pourront être mieux déterminés une fois les outils de développement et l’architecture de base choisis.

### 3.1.3 Tests de données et d’intégrité de base de données
Il est difficile d’identifier des tests de données et d’intégrité de la base de données à ce stade-ci de notre projet. La gestion des données ainsi que les outils de base de données ne sont pas encore définis. Des tests seront ajoutés lorsque la nature du système de gestion de base de données sera choisi. Pour l’instant, le focus est mis sur les tests fonctionnels.

# 4. Cas de Tests
## 4.1 Fonctionnement général


## 4.2  Gestion des utilisateurs
par Josaphat

### 4.2.1.1 Objet du test
Le système doit permettre à un utilisateur de créer un compte utilisateur avec des privilèges selon les rôles.

### 4.2.1.2 Références à l’inventaire des tests
TS[2.1]

### 4.2.1.3 Scénario de test

|Étape|Point de contrôle?|Description|Valeur à saisir|Valeur attendue|
|------|------|------|------|------|
1|Non|Cliquer sur le menu d’inscription|Aucune|La page d’inscription|
2|Oui|Remplir le formulaire d’inscription|Nom, prénom, adresse courriel, mot de passe.|L’application vérifie les champs remplis par l’utilisateur|
3|Oui|L’utilisateur clique veut s’enregistrer|Cliquer sur le bouton “S’enregistrer”|Informer à l’utilisateur qu’il est bien inscrit|Faire la valeur attendue de l'étape 3 et 4 de TS[2.2]|


### 4.2.2.1 Objet du test
L’application doit permettre à un utilisateur de se connecter grâce à son compte d’utilisateur et un mot de passe.

### 4.2.2.2  Références à l’inventaire des tests
TS[2.2]

### 4.2.2.3 Scénario de test
|Étape|Point de contrôle?|Description|Valeur à saisir|Valeur attendue|
|------|------|------|------|------|
1|Non|L’utilisateur clique sur le menu login|Aucune|La page de connexion contenant le formulaire de connexion|
2|Oui|L’utilisateur rempli le formulaire de connexion|Nom et mot de passe|L’application vérifie les champs remplis par l’utilisateur|
3|Oui|L’utilisateur veut se connecter|Cliquer sur le bouton “Se connecter”|Redirection vers la page d’accueil; création d’une session pour l’utilisateur|
4|Oui|Demande des privileges|Faire une demande au gestionnaire du projet ou du système.|Obtenir des privileges|

## 4.3 Gestion des projets
par Damien et Etienne

### 4.3.1.1 Objet du test
L’administrateur de projet doit pouvoir définir le corpus à annoter (téléverser des documents).

### 4.3.1.2 Références à l’inventaire des tests
TS[3.1]

### 4.3.1.3 Scénario de test
par Damien

|Étape|Point de contrôle?|Description|Valeur à saisir|Valeur attendue|
|------|------|------|------|------|
1|Non|Se connecter à l’application avec un compte “Administrateur de projet”|Login et password de l’administrateur de projet| |
2|Non|Création d’un nouveau corpus|Saisir le nom du nouveau corpus à annoter| |
3|Oui|Téléverser les documents|Le chemin des documents sur la machine source du téléversement|1-Succès lors du téléversement du fichier + Texte présent dans le corpus (Cas d’erreur) 2-Succès lors du téléversement du fichier + Texte présent dans le corpus (Nominal)|

### 4.3.2.1 Objet du test
Un administrateur de projet doit pouvoir téléverser des fichiers de type texte (.txt) qui eux seront convertis en fichier de type xml.

### 4.3.2.2 Références à l’inventaire des tests
TS[3.2]

### 4.3.2.3 Scénario de test
par Etienne

|Étape|Point de contrôle?|Description|Valeur à saisir|Valeur attendue|
|------|------|------|------|------|
1|Non|Cliquer sur le projet cible|Cliquer sur le projet cible| |
2|Oui|Ouvrir l’interface de téléversement en cliquant sur “Télécharger”|Le chemin du fichier sur la machine locale|L’interface de téléversement|
3|Oui|Téléverser le fichier texte|Cliquer le bouton «Téléverser»|“Téléchargement effectué avec succès”|
4|Oui|Vérification de la présence du fichier téléversé sur la machine cible|Aucune|Document cible apparaissant dans le projet.|

### 4.3.3.1 Objet du test
L’administrateur de projet doit pouvoir définir les catégories du corpus.

### 4.3.3.2 Références à l’inventaire des tests
TS[3.3]

### 4.3.3.3 Scénario de test
par Etienne

|Étape|Point de contrôle?|Description|Valeur à saisir|Valeur attendue|
|------|------|------|------|------|
1|Non|Ouverture du corpus cible|Double clique sur le corpus cible| |
2|Oui|Ouvrir l’interface de l’administrateur du corpus|Clique sur le gestionnaire de corpus| |
3|Oui|Ajouter ou supprimer une catégorie.|Clique sur ajout/suppression de catégories|Succès lors du téléversement du fichier + Texte présent dans le corpus (cas d’erreur et cas nominal)|
4|Oui|Vérification de la présence des modifications de catégorie appliquées.|Aucune| |

## 4.4 Annotation des documents
par Wisdom

### 4.4.1.1 Objet du test
L'utilisateur doit pouvoir sélectionner un fichier à annoter si ce fichier fait partie de son projet

### 4.4.1.2 Références à l’inventaire des tests
TS[4.1]

### 4.4.1.3 Scénario de test
|Étape|Point de contrôle?|Description|Valeur à saisir|Valeur attendue|
|------|------|------|------|------|
1|Non|Parcourir la liste des fichiers de texte|Aucune| |
2|Oui|Cliquer sur un fichier|Aucune|Le document annoté apparaît à l’écran|
3|Non|Affichage du fichier texte|Aucune| |

### 4.4.2.1 Objet du test
Le logiciel doit permettre à un utilisateur autorisé de supprimer une annotation existante ou ajouter une nouvelle annotation

### 4.4.2.2  Références à l’inventaire des tests
TS[4.4]

### 4.4.2.3 Scénario de test
|Étape|Point de contrôle?|Description|Valeur à saisir|Valeur attendue|
|------|------|------|------|------|
1|Non|Cliquer sur le texte|Aucune| |
2|Oui|Cliquer sur ajouter annotation|Aucune| |
3|Non|Ajout d’annotation|Aucune|Le texte apparaît comme annoté|
4|Oui|Enregistrements des modifications|Aucune| |

### 4.4.3.1 Objet du test
Supprimer une annotation

### 4.4.3.2  Références à l’inventaire des tests
TS[4.4]

### 4.4.3.3  Scénario de test
|Étape|Point de contrôle?|Description|Valeur à saisir|Valeur attendue|
|------|------|------|------|------|
1|Non|Cliquer sur le texte|Aucune| |
2|Non|Cliquer l’annotation|Aucune| |
3|Non|Effacer toute l’annotation / Cliquer sur supprimer l’annotation|Aucune| |
4|Oui|Confirmation de la suppression de l’annotation|Aucune| |
5|Oui|Suppression et enregistrement|Aucune| |

## 4.5  Consultation et téléchargement des documents
par Mélanie

### 4.5.1.1 Objet du test
Un lecteur doit pouvoir consulter un corpus ou un texte.

### 4.5.1.2 Références à l’inventaire des tests
TS[5.1]

### 4.5.1.3 Scénario de test
|Étape|Point de contrôle?|Description|Valeur à saisir|Valeur attendue|
|------|------|------|------|------|
|1|Oui|Cliquer sur le corpus cible|Aucune|L’interface corpus|
2|Oui|Sélectionner le texte cible|Aucune|L’interface texte avec le texte cible et ses annotations|
3|Oui|Visualiser un minimum de trois annotations.|Aucune|L’interface texte avec le texte et ses annotations|

### 4.5.2.1 Objet du test
Un lecteur doit pouvoir télécharger un texte annoté sur la machine locale.

### 4.5.2.2 Références à l’inventaire des tests
TS[5.2]

### 4.5.2.3 Scénario de test
|Étape|Point de contrôle?|Description|Valeur à saisir|Valeur attendue|
|------|------|------|------|------|
1|Non|Ouverture du corpus cible|Double clique sur le corpus cible|Double clique sur le corpus cible|Ouverture du corpus cible|
2|Non|Sélection du texte cible|Clique sur le texte cible|Aucune|
3|Oui|Ouvrir l’interface de téléchargement|Le chemin du téléchargement sur la machine locale|Interface de téléchargement
4|Oui|Télécharger|Cliquer sur le bouton “Télécharger”|“Téléchargement effectué avec succès”|
5|Oui|Vérification de la présence du document téléversé sur la machine cible|Aucune|Document cible apparaissant sur la machine locale.|

### 4.5.3.1 Objet du test
Un lecteur doit pouvoir télécharger un corpus sur la machine locale.

### 4.5.3.2 Références à l’inventaire des tests
TS[5.2]

### 4.5.3.3 Scénario de test
|Étape|Point de contrôle?|Description|Valeur à saisir|Valeur attendue|
|------|------|------|------|------|
1|Non|Sélection du corpus cible|Clique sur le corpus cible|Interface de téléchargement|
2|Oui|Ouvrir l’interface de téléchargement en cliquant sur “Télécharger”|Le chemin du téléchargement sur la machine local|“Téléchargement effectué avec succès”|
3|Oui|Télécharger|Cliquer sur le bouton “Télécharger”|Fichier cible (corpus) avec tous ses sous-fichiers (textes) apparaissant sur la machine locale.|
4|Oui|Vérification de la présence du fichier et de ses documents téléversé sur la machine cible|Aucune|Interface de téléchargement|

## 4.6 Sécurité
par Abdias

### 4.6.1.1 Objet du test
Le système doit permettre à un utilisateur de créer un compte utilisateur avec des privilèges selon les rôles et de pouvoir accéder à l’application avec ses identifiants. (Normal Flow)

### 4.6.1.2 Références à l’inventaire des tests
TS[6.1]

### 4.6.1.3 Scénario de test
|Étape|Point de contrôle?|Description|Valeur à saisir|Valeur attendue|
|------|------|------|------|------|
1|Non|Ouvrir la page d'accueil|l’URL de l’application|La page d’accueil avec les champs de connexion|
2|Oui|Entrer ses identifiants|Nom d’utilisateur et mot de passe|Confirmation d’acces|
3|Oui|Accéder aux documents et fonctionnalités appropriés|Cliquer sur un document pré-autorisé|Documents disponibles|

### 4.6.2.1 Objet du test
L’application doit permettre de gérer les accès et les restrictions aux projets et doc.

### 4.6.2.2 Références à l’inventaire des tests
TS[6.2]

### 4.6.2.3 Scénario de test
|Étape|Point de contrôle?|Description|Valeur à saisir|Valeur attendue|
|------|------|------|------|------|
1|Oui|Accéder à son compte|Vérification des documents disponibles|Visualiser le document sélectionné|
2|Oui|Sélectionner le document|Clique sur le fichier|L’acces au document|
3|Oui|Pouvoir manipuler le document accéder|Les différentes manipulations du document selon le privilege|Le système enregistre les dernières modifications|

# 5. Outils de tests
L’avancement du projet et de l’élaboration des tests, au moment de la rédaction de ce plan de test, ne permet pas de faire une présentation, ou énumération, exhaustive des outils de tests. Cependant, il est possible d’évoquer quelques outils qui seront potentiellement utilisés. Le langage pressenti pour le développement de l’application est JavaScript, de ce fait, le framework de test pourrait être QUnit. Pour les tests de performances, Apache JMeter, est un logiciel écrit en Java permettant d’effectuer des tests de charges ou autres tests de performances. SonarQube permettra d’assurer en continu la qualité du code écrit. Pour le test plus automatique des interfaces graphiques et des enchaînements de celles-ci, il existe l’outil Selenium. D’autres outils de tests pourront être utilisés pour la suite du projet.

* [Selenium](http://www.seleniumhq.org/)
* [SonarQube](https://www.sonarqube.org/)
* [QUnit](https://qunitjs.com/)
* [Apache JMeter](http://jmeter.apache.org/)

# 6. Jalons du projet / Agenda pour les tests

|Activité|Effort|Début|Fin|
|------|------|------|------|
|Planification des tests| |18 Septembre 2017|24 Septembre 2017|
|Conception des tests| |25 Septembre 2017|02 Octobre 2017|
|Implémentation des tests| |24 Octobre 2017|01 Novembre 2017|
|Exécution des tests| |01 Decembre 2017|08 Decembre 2017|
|Évaluation des tests| |09 Decembre 2017|20 Décembre 2017|

# 7. Résumé des résultats des tests
Cette section sera à compléter ultérieurement, une fois les tests effectués.

# 8. Identification des artéfacts

|Document|Disponibilité|Revu|Ressource|Notes|
|------|------|------|------|------|
|Spécification des exigences|Oui| |[Cahier des charges v1.0](https://github.com/iglewski/UQO-Annotator/wiki/Cahier-des-charges)| |
|Spécification des cas d’utilisation|Partielle| |[Cahier des charges v1.0](https://github.com/iglewski/UQO-Annotator/wiki/Cahier-des-charges)| |
|Réalisation des cas d’utilisation|Partielle| | [Cahier des charges v1.0](https://github.com/iglewski/UQO-Annotator/wiki/Cahier-des-charges)| |
|Prototype d’interface utilisateur|Non| | |À faire|
|Architecture logicielle|Non| | |À faire dans une étape ultérieure du projet|
|Plan de développement logiciel|Non| | | |

# 9. Biens livrables

|Élément livrable|Auteur(s)|Destinataire(s)|Date de livraison|
|------|------|------|------|
Plan de tests|Équipe 1|Prof. Iglewski|2 octobre 2017|
Description des tests|Équipe 1|Prof. Iglewski|30 octobre 2017*|
Journal d’exécution des tests initial|Équipe 1|Prof. Iglewski, équipe 1|27 octobre 2017*|
Rapport d’anomalies initial|Équipe 1|Prof. Iglewski, équipe 1|27 octobre 2017*|
|Journaux de d’exécution des tests subséquents|Équipe 1|Prof. Iglewski, équipe 1|À chaque semaine suivant le premier journal*|
|Rapports d’anomalies subséquents|Équipe 1|Prof. Iglewski, équipe 1|À chaque semaine suivant le premier rapport*|

\* Sujet à changement


-->
