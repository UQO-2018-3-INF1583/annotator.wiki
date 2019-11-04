**1. Tests d'interface utilisateur**

     a. Tests de l'interface de gestion des utilisateurs

**Type de test** : Test d’interface, test à boîte noire parce qu’on ne regarde pas de code.

**Objectif** : Vérifier que le rôle affiché est correct

**Référence au cahier de charges** : 3.4 interface administratration du système

**Technique pour tester** : On utilise l’interface de gestion d’utilisateurs pour vérifier l’affichage du rôle.

**Critère de succès** : Tous les affichages de rôles correspondent aux valeurs attendues.

**Considérations particulières** : Il faut être connecté à Internet, il faut aussi qu’il y ait au moins un compte de chaque rôle.

_Scénario de test 1.a_

| Étape | Point de contrôle ? | Description | Valeur à saisir | Valeurs attendues |
| ------------- | ------------- | ---------- | --------- | -------- |
|  1  |  | Un administrateur du système se connecte.  |  | Connexion réussie  |
|  2  |  | Cet administrateur accède à l’interface de gestion d’utilisateurs.   |  |  La fenêtre de la gestion d’utilisateur s’ouvre  |
|  3  |  | Vérifier que la colonne qui représente le rôle dans la ligne correspondante à un visiteur affiche « Visiteur » | |  |

_Scénario de test 1.b_

| Étape | Point de contrôle ? | Description | Valeur à saisir | Valeurs attendues |
| ------------- | ------------- | ---------- | --------- | -------- |
|  1  |  | Un administrateur du système se connecte.  |  |   |
|  2  |  | Cet administrateur accède à l’interface de gestion d’utilisateurs.   |  |    |
|  3  |  | Vérifier que la colonne qui représente le rôle dans la ligne correspondante à un membre affiche « Membre » | |  |

_Scénario de test 1.c_

| Étape | Point de contrôle ? | Description | Valeur à saisir | Valeurs attendues |
| ------------- | ------------- | ---------- | --------- | -------- |
|  1  |  | Un administrateur du système se connecte.  |  |   |
|  2  |  | Cet administrateur accède à l’interface de gestion d’utilisateurs.   |  |    |
|  3  | Oui | Vérifier que la colonne qui représente le rôle dans la ligne correspondante à un administrateur affiche « Administrateur » | |  |

**2. Restriction des accès à l’interface de gestion des utilisateurs**

**Type de test** : Test d’interface

**Objectif** : Vérifier la restriction de l’accès à la page User Manager.

**Référence au cahier de charges** : 2.1.3 (interface user manager )

**Technique pour tester** : on va vérifier via l’interface l’accès des trois types d’utilisateur (visiteur, membre et admin système) à l’interface UserManager

**Critère de succès** : Un administrateur système accède à l’interface

**Considérations particulières** : N/A

_Scénario de test 2.a_

| Étape | Point de contrôle ? <br> [Oui / Non] | Description | Valeur à saisir | Valeurs attendues |
| ------------- | ------------- | ---------- | --------- | -------- |
| 1  | Non | Connexion avec un compte admin système  |  | Utilisateur connecté  |
| 2 | Oui  | On accède à la page UserManager  |   | Accès autorisé  |

_Scénario de test 2.b_

| Étape | Point de contrôle ? <br> [Oui / Non] | Description | Valeur à saisir | Valeurs attendues |
| ------------- | ------------- | ---------- | --------- | -------- |
| 1  | Non | Connexion avec un compte membre |  | Utilisateur connecté  |
| 2 | Oui  | On accède à la page UserManager  |   | Redirection vers l'index |

_Scénario de test 2.c_

| Étape | Point de contrôle ? <br> [Oui / Non] | Description | Valeur à saisir | Valeurs attendues |
| ------------- | ------------- | ---------- | --------- | -------- |
| 1  | Non | Connexion avec un compte lecteur |  | Utilisateur connecté  |
| 2 | Oui  | On accède à la page UserManager  |   | Redirection vers l'index |
