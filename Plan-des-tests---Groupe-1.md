# Plan des tests - Groupe 1 (Automne 2019)
## II [header 2]
### III [header 3]

|Étape|Point de contrôle?|Action|Valeurs à saisir|Valeurs attendues|
|[numero de l'etape]|[si oui ou non un resultat est compare]|[action du test]|[input]|[expected output]|

Attention: Les points de contrôle indiquent les endroits où vous devez comparer les résultats obtenus par vos tests et les valeurs attendues, représentant une exécution sans problèmes.

## 1. Gestion de projet (Project Manager)

### Test 1.1 - Changement d'état d'un projet

**Objectif** : Vérifier qu'il est possible pour un utilisateur de l'application de modifier l'état du projet à travers l'interface Gestion de projet
 
**Références**: [reference au cahier des charges]
 
**Technique**: Test fonctionnel

**Critère de succès**: L'état du projet est sauvegardé suite à une modification et reste inchanger lorsque le projet est resélectionné

**Considérations particulières**: L'utilisateur doit être un administrateur du projet qui est sélectionné

#### Scénario du test 1.1

|Étape|Point de contrôle?|Action|Valeurs à saisir|Valeurs attendues|
|--- |--- |--- |--- |--- |
|1|non|sélection d'un projet dans la liste des projets (cliquer sur l'option view)|N\A|N\A|
|2|oui|sélection d'un état en cliquant sur le dropdown|'Finish'|'Finish'|
|3|non|Cliquer sur l'option de sauvegarde d'un projet|N\A|N\A|
|4|non|Retourner sur l'interface de sélection de projet|N\A|N\A|
|5|oui|Sélectionner le même projet qu'à l'étape 1|N\A|'Finish'|

**Résumé du test**: L'utilisateur sélectionne un projet dont il est l'un des administrateurs et clique sur le dropdown pour l'état d'un projet. Sélectionne l'état 'Finish' et l'état devrait maintenant être 'Finish'. L'utilisateur sauvegarde le projet et l'état est sauvegardé dans la base de données. L'utilisateur retourne sur l'interface de sélection de projet et la 'state' devrait être 'Finish' du projet sélectionné au début du test.


### Test 1.2 - Test des Entités

**Objectif** :

**Références**:

**Technique**:

**Critère de succès**:

**Considérations particulières**:

#### Scénario du test 1.2

|Étape|Point de contrôle?|Action|Valeurs à saisir|Valeurs attendues|
|--- |--- |--- |--- |--- |
|1|POINT DE CONTRÔLE|ACTION|N\A|N\A|
|2|POINT DE CONTRÔLE|ACTION|N\A|N\A|
|3|POINT DE CONTRÔLE|ACTION|N\A|N\A|
|4|POINT DE CONTRÔLE|ACTION|N\A|N\A|
|5|POINT DE CONTRÔLE|ACTION|N\A|N\A|

**Résumé du test**:

### Test 1.3 - Test des Relations

**Objectif** :

**Références**:

**Technique**:

**Critère de succès**:

**Considérations particulières**:

#### Scénario du test 1.3

|Étape|Point de contrôle?|Action|Valeurs à saisir|Valeurs attendues|
|--- |--- |--- |--- |--- |
|1|POINT DE CONTRÔLE|ACTION|N\A|N\A|
|2|POINT DE CONTRÔLE|ACTION|N\A|N\A|
|3|POINT DE CONTRÔLE|ACTION|N\A|N\A|
|4|POINT DE CONTRÔLE|ACTION|N\A|N\A|
|5|POINT DE CONTRÔLE|ACTION|N\A|N\A|

**Résumé du test**:

### Test 1.4 - Test des Évènements

**Objectif** :

**Références**:

**Technique**:

**Critère de succès**:

**Considérations particulières**:

#### Scénario du test 1.4

|Étape|Point de contrôle?|Action|Valeurs à saisir|Valeurs attendues|
|--- |--- |--- |--- |--- |
|1|POINT DE CONTRÔLE|ACTION|N\A|N\A|
|2|POINT DE CONTRÔLE|ACTION|N\A|N\A|
|3|POINT DE CONTRÔLE|ACTION|N\A|N\A|
|4|POINT DE CONTRÔLE|ACTION|N\A|N\A|
|5|POINT DE CONTRÔLE|ACTION|N\A|N\A|

**Résumé du test**:

### Test 1.5 - Test des Attributs

**Objectif** :

**Références**:

**Technique**:

**Critère de succès**:

**Considérations particulières**:

#### Scénario du test 1.5

|Étape|Point de contrôle?|Action|Valeurs à saisir|Valeurs attendues|
|--- |--- |--- |--- |--- |
|1|POINT DE CONTRÔLE|ACTION|N\A|N\A|
|2|POINT DE CONTRÔLE|ACTION|N\A|N\A|
|3|POINT DE CONTRÔLE|ACTION|N\A|N\A|
|4|POINT DE CONTRÔLE|ACTION|N\A|N\A|
|5|POINT DE CONTRÔLE|ACTION|N\A|N\A|

**Résumé du test**:

## 2. Gestion de projet (Project Manager)

### Test 2.1 - Création d'un projet

**Objectif** : Vérifier s'il est possible pour un administrateur de l'application de créer un projet via l’interface 3.2.1 Gestion de projet

**Références**: [Cahier des charges](https://github.com/UQO-2019-INF1583/annotator/wiki/Cahier-des-charges#322-cr%C3%A9ation-dun-projet-createproject):

**Technique**: Test de la boîte noire

**Critère de succès**: Le projet doit pouvoir être sauvegardé avec avec les bonnes informations et être disponible pour accès après sa création

**Considérations particulières**: Seul un administrateur peut voir l'onglet Admin qui permet de peut créer un projet

#### Scénario du test 2.1

|Étape|Point de contrôle?|Action|Valeurs à saisir|Valeurs attendues|
|--- |--- |--- |--- |--- |
|1|OUI|Cliquer sur Create dans l'onglet Admin|N\A|Affichage de la fenêtre de création de projets|
|2|OUI|Cliquer de nouveau sur Create|N\A|Le projet est sauvegardé et s'affiche dans la liste des projets|
|3|POINT DE CONTRÔLE|ACTION|N\A|N\A|
|4|POINT DE CONTRÔLE|ACTION|N\A|N\A|
|5|POINT DE CONTRÔLE|ACTION|N\A|N\A|

**Résumé du test**: L'utilisateur clique sur l'onglet Admin. Il clique ensuite sur le bouton Create. La fenêtre "Create a new project" s'ouvre. L'utilisateur saisit le nom du projet et son descriptif. Il clique sur Create. La fenêtre de création de projet disparait et le projet s'affiche dans la liste des projets. 

### Test 2.2 - Barre de recherche

**Objectif** :

**Références**:

**Technique**:

**Critère de succès**:

**Considérations particulières**:

#### Scénario du test 2.2

|Étape|Point de contrôle?|Action|Valeurs à saisir|Valeurs attendues|
|--- |--- |--- |--- |--- |
|1|POINT DE CONTRÔLE|ACTION|N\A|N\A|
|2|POINT DE CONTRÔLE|ACTION|N\A|N\A|
|3|POINT DE CONTRÔLE|ACTION|N\A|N\A|
|4|POINT DE CONTRÔLE|ACTION|N\A|N\A|
|5|POINT DE CONTRÔLE|ACTION|N\A|N\A|

**Résumé du test**:

### Test 2.3 - Paramètres de projet

**Objectif** :

**Références**:

**Technique**:

**Critère de succès**:

**Considérations particulières**:

#### Scénario du test 2.3

|Étape|Point de contrôle?|Action|Valeurs à saisir|Valeurs attendues|
|--- |--- |--- |--- |--- |
|1|POINT DE CONTRÔLE|ACTION|N\A|N\A|
|2|POINT DE CONTRÔLE|ACTION|N\A|N\A|
|3|POINT DE CONTRÔLE|ACTION|N\A|N\A|
|4|POINT DE CONTRÔLE|ACTION|N\A|N\A|
|5|POINT DE CONTRÔLE|ACTION|N\A|N\A|

**Résumé du test**:

### Test 2.4 - Statistiques de projet

**Objectif** : Vérifier les statistiques et l'historique fonctionne

**Références**: [cahier des charges](https://github.com/UQO-2019-INF1583/annotator/wiki/Cahier-des-charges#60-historique-):

**Technique**: 

**Critère de succès**:

**Considérations particulières**:

#### Scénario du test 2.4

|Étape|Point de contrôle?|Action|Valeurs à saisir|Valeurs attendues|
|--- |--- |--- |--- |--- |
|1|POINT DE CONTRÔLE|ACTION|N\A|N\A|
|2|POINT DE CONTRÔLE|ACTION|N\A|N\A|
|3|POINT DE CONTRÔLE|ACTION|N\A|N\A|
|4|POINT DE CONTRÔLE|ACTION|N\A|N\A|
|5|POINT DE CONTRÔLE|ACTION|N\A|N\A|

**Résumé du test**:







