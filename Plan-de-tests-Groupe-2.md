#### **Plan de tests – groupe 2**

#### **4.1.4.1 Éléments de l&#39;interface graphique des filtres**

1. Test pour vérifier que l&#39;interface du tableau de filtres est affichée

- **Le type de test :**

Fonctionnel, on vérifie le fonctionnement d&#39;une composante.

Boîte noire, on ne regarde pas le code

- **Référence au** [**cahier des charges**](https://github.com/UQO-2018-3-INF1583/annotator/wiki):

Section 4.1.4.1 :  Éléments de l&#39;interface graphique des filtres.

Fonction 1 :  Le tableau de filtres se trouve à droite de l&#39;écran puis offre une liste de filtres disponibles pour le document en question.

- **Les objectifs principaux :** vérifier que l&#39;interface du tableau de filtres est affichée, qu&#39;on peut voir la liste de filtres et qu&#39;ils sont à la bonne position dan l&#39;écran.

**Description de scénario 1 (défaut) :**

1. L&#39;utilisateur ouvre la page du document à annoter.
2. Les filtres et les annotations se chargent.
3. L&#39;utilisateur vérifie la position du tableau de filtres dans l&#39;interface graphique, elle doit être à droite du document.
4. Puis l&#39;utilisateur vérifie qu&#39;il y a des filtres affichées dans le tableau.

- **Contraintes liées à ce scénario :**

1. Existence des filtres disponibles pour le document en question, dans le tableau de filtres.
2. Existence d&#39;un document et d&#39;un projet auquel l&#39;utilisateur a accès.
3. Un utilisateur doit faire les étapes demandées de lui pour effectuer ce test. Intervention humaine. Existence d&#39;un document et d&#39;un projet auquel l&#39;utilisateur a accès.

- ****** Les données en entrée, les résultats attendus et les critères de validation :**

1. Données en entrée: N/A
2. Les résultats attendus: la table est affichée à droite de l&#39;écran puis elle contient des filtres.
3. Critère de validation : L&#39;utilisateur peut facilement voir la table et les filtres.





1. Test pour vérifier que l&#39;utilisateur peut ajouter ou supprimer des annotations dans le texte.

- **Le type de test :**

Fonctionnel, on vérifie le fonctionnement d&#39;une composante.

Boîte noire, on ne regarde pas le code

- **Référence au** [cahier des charges](https://github.com/UQO-2018-3-INF1583/annotator/wiki) ** **** :**

Section 4.1.4.1 : Éléments de l&#39;interface graphique des filtres.

Fonction 2 :  L&#39;utilisateur pourra annoter le texte, en sélectionnant une partie du texte puis en faisant un clic-droit, l&#39;option &quot;ajouter une annotation&quot; va être affichée si le texte n&#39;est pas annoté et l&#39;option &quot;supprimer une annotation&quot; si le texte est annoté.

- **Les objectifs principaux:** vérifier que l&#39;utilisateur peut ajouter ou supprimer des annotations dans le texte.

**Description de scénario 1 (Ajout d&#39;une annotation) : **

1. L&#39;utilisateur ouvre la page du document à annoter.
2. Les filtres et les annotations se chargent.
3. L&#39;utilisateur sélectionne un segment de texte pas annoté.
4. L&#39;utilisateur effectue un clic-droit sur le segment,
5. Une fenêtre d&#39;options apparaît
6. Sélectionner l&#39;option &quot;nouvelle d&#39;annotation&quot;
7. Le texte va être coloriée dans la couleur du filtre de cette annotation et le nom du filtre va apparaître au-dessus du segment annoté.

- **Contraintes liées à ce scénario :**

1. Existence des filtres disponibles pour le document en question, dans le tableau de filtres.
2. Existence d&#39;un document et d&#39;un projet auquel l&#39;utilisateur a accès.
3. Un utilisateur doit faire les étapes demandées de lui pour effectuer ce test. Intervention humaine.
4. Existence d&#39;un document et d&#39;un projet auquel l&#39;utilisateur a accès.
5. Un utilisateur doit avoir le droit d&#39;annoter le document.

- ****** Les données en entrée, les résultats attendus et les critères de validation :**

1. Données en entrée: N/A
2. Les résultats attendus: Le segment de texte est annoté.
3. Critère de validation : L&#39;utilisateur peut facilement annoter le texte.





**Description de scénario 2 (Supprimer une annotation) : **

1. L&#39;utilisateur ouvre la page du document à annoter.
2. Les filtres et les annotations se chargent.
3. L&#39;utilisateur sélectionne un segment de texte annoté.
4. L&#39;utilisateur effectue un clic-droit sur le segment.
5. Une fenêtre d&#39;options apparaît
6. Sélectionner l&#39;option &quot;supprimer l&#39;annotation&quot;
7. Le texte va se de-colorier et le nom du filtre va disparaitre au-dessus du segment annoté.

- **Contraintes liées à ce scénario :**

1. Existence des filtres disponibles pour le document en question, dans le tableau de filtres.
2. Existence d&#39;un document et d&#39;un projet auquel l&#39;utilisateur a accès.
3. Existence de segments annotés dans le texte.
4. Un utilisateur doit faire les étapes demandées de lui pour effectuer ce test. Intervention humaine.
5. Existence d&#39;un document et d&#39;un projet auquel l&#39;utilisateur a accès.
6. Un utilisateur doit avoir le droit d&#39;annoter le document.

- ****** Les données en entrée, les résultats attendus et les critères de validation :**

1. Données en entrée: N/A
2. Les résultats attendus: Le segment de texte est annoté.
3. Critère de validation : L&#39;utilisateur peut facilement enlever une annotation dans le texte.





3. Test pour vérifier la correspondance des couleurs des annotations dans le texte

- **Le type de test :**

Fonctionnel, on vérifie le fonctionnement d&#39;une composante.

Boîte noire, on ne regarde pas le code

- **Référence au** [cahier des charges](https://github.com/UQO-2018-3-INF1583/annotator/wiki) ** **** :**

Section4.1.4.1 : Éléments de l&#39;interface graphique des filtres

Fonction 3 : Les couleurs des annotations doivent être les mêmes dans le texte et l&#39;index de filtres.

- **Les objectifs principaux;** vérifier que les couleurs des annotations dans le texte correspondent aux couleurs de leur genre dans le filtre positionné à droite de l&#39;écran

**Description de scénario 1 (défaut) :**

1. L&#39;utilisateur ouvre la page du document à annoter.
2. L&#39;utilisateur attend le chargement des filtres et des annotations dans le texte.
3. L&#39;utilisateur sélectionne un segment de texte pas annoté.
4. L&#39;utilisateur ajoute une annotation pour ce segment.
5. L&#39;utilisateur vérifie que la couleur de ce segment de texte annoté correspond à la couleur du filtre
6. L&#39;utilisateur répète les actions 3 à 5 pour les autres filtres disponibles du document.

- **Contraintes liées à ce scénario :**

1. Existence des filtres disponibles pour le document en question, dans le tableau de filtres.
2. Existence d&#39;un document et d&#39;un projet auquel l&#39;utilisateur a accès.
3. Un utilisateur doit faire les étapes demandées de lui pour effectuer ce test. Intervention humaine.
4. Existence d&#39;un document et d&#39;un projet auquel l&#39;utilisateur a accès.
5. Un utilisateur doit avoir le droit d&#39;annoter le document.

- ****** Les données en entrée, les résultats attendus et les critères de validation.**

1. Données en entrée: N/A
2. Les résultats attendus: Les couleurs des annotations dans le texte correspondent aux couleurs des filtres correspondants dans la table des filtres située à droite de l&#39;écran.
3. Critère de validation : L&#39;utilisateur peut facilement distinguer entre les couleurs des filtres.





 4 Test pour la mise à jour de la table des filtres et la désactivation d&#39;un filtre d&#39;annotation.

- **Le type de test :**

Fonctionnel, on vérifie le fonctionnement d&#39;une composante.

Boîte noire, on ne regarde pas le code

- **Référence au** [**cahier des charges**](https://github.com/UQO-2018-3-INF1583/annotator/wiki):

Section4.1.4.1 :  Éléments de l&#39;interface graphique des filtres.

Fonction 4 :  Quand un utilisateur supprime la dernière annotation d&#39;un certain genre, le tableau de filtres doit se mettre à jour et décocher le filtre de cette annotation dans le tableau de filtres de ce document.

- **Les objectifs principaux:** La mise à jour de la table des filtres et la suppression d&#39;un genre d&#39;annotation.

**Une description de scénario 1 (défaut)**

1. L&#39;utilisateur ouvre la page du document à annoter.
2. L&#39;utilisateur attend le chargement des filtres et des annotations dans le texte.
3. L&#39;utilisateur sélectionne un segment de texte annoté.
4. L&#39;utilisateur fait un clic-droit sur une annotation dans le texte d&#39;un certain genre
5. L&#39;utilisateur choisit l&#39;option de la supprimer
6. L&#39;utilisateur répète les actions 3 à 5 pour tous les annotations d&#39;un genre dans le texte, jusqu&#39;à ce que tous les annotations de ce genre dans le texte sont enlevées.
7. L&#39;utilisateur vérifier que le filtre de ce genre d&#39;annotation est en état inactif ou décochée dans la table des filtres.

- **Contraintes liées à ce scénario :**

1. Existence des filtres disponibles pour le document en question, dans le tableau de filtres.
2. Existence d&#39;un document et d&#39;un projet auquel l&#39;utilisateur a accès.
3. Existence de segments annotés dans le texte.
4. Un utilisateur doit faire les étapes demandées de lui pour effectuer ce test. Intervention humaine.
5. Existence d&#39;un document et d&#39;un projet auquel l&#39;utilisateur a accès.
6. Un utilisateur doit avoir le droit d&#39;annoter le document.

- ****** Les données en entrée, les résultats attendus et les critères de validation.**

1.
  1. Données en entrée: N/A
  2. Les résultats attendus: Une fois la dernière annotation d&#39;un genre est supprimée du texte, le filtre se met à jour et se montre dans un état inactif ou décochée.
  3. Critère de validation : L&#39;utilisateur peut facilement distinguer entre un filtre inactif (décoché) et actif (coché)



5 Test pour vérifier que l&#39;utilisateur peut ajouter un filtre dans le tableau de filtres et consulter la liste de filtres existantes dans l&#39;index des filtres central.

- **Le type de test :**

Fonctionnel, on vérifie le fonctionnement d&#39;une composante.

Boîte noire, on ne regarde pas le code

- **Référence au** [**cahier des charges**](https://github.com/UQO-2018-3-INF1583/annotator/wiki):

Section 4.1.4.1 :  Éléments de l&#39;interface graphique des filtres

Fonction 5 :  Le tableau de filtres doit avoir une section dans l&#39;interface graphique ou l&#39;utilisateur peut en ajouter un nouveau filtre. Cette section peut ressembler à, par exemple, un bouton &quot;Add Filter&quot; en bas de la liste des filtres. Aussi, en cliquant ce bouton, une fenêtre doit être affichée pour l&#39;utilisateur où il peut écrire le nom du nouveau filtre et le sauvegarder. Cette fenêtre doit aussi donner à l&#39;utilisateur une liste de filtres existantes dans l&#39;index central de filtres du projet puis l&#39;option de sélectionner un de ces filtres.

- **Les objectifs principaux:** vérifier que l&#39;utilisateur peut ajouter un filtre dans le tableau de filtres et consulter la liste de filtres existantes dans l&#39;index des filtres central d&#39;un projet.

**Description de scénario 1 (définir un nouveau filtre pour le document) :**

1. L&#39;utilisateur ouvre la page du document à annoter.
2. L&#39;utilisateur attend le chargement des filtres et des annotations dans le texte.
3. L&#39;utilisateur repère le bouton &quot;Add Filter&quot;, situe sur en bas du tableau de filtres.
4. L&#39;utilisateur clique sur le bouton &quot;Add Filter&quot;
5. Une fenêtre va apparaître. Une boite texte avec une boite déroulante vont être dans cette fenêtre où l&#39;utilisateur pourra écrire le nom d&#39;un nouveau filtre ou sélectionner un filtre de la liste déroulante.
6. L&#39;utilisateur écrit le nom d&#39;un nouveau filtre
7. L&#39;utilisateur accepte les changements.
8. L&#39;interface graphique se rafraîchit et met à jour le tableau des filtres
9. L&#39;utilisateur vérifie que le nouveau filtre est dans le tableau des filtres

- **Contraintes liées à ce scénario :**

1. Existence d&#39;un document et d&#39;un projet auquel l&#39;utilisateur a accès.
2. Existence d&#39;un tableau de filtres avec le bouton « Add Filter » et la fenêtre d&#39;options d&#39;ajout de filtres.
3. Existence d&#39;un projet auquel le document en question fait partie.
4. Existence d&#39;un Index central de filtres pour le projet
5. Existence d&#39;un lien entre la table de filtres d&#39;un document et l&#39;index central de filtres.
6. Un utilisateur doit faire les étapes demandées de lui pour effectuer ce test. Intervention humaine.
7. Un utilisateur doit avoir accès au document.
8. Un utilisateur doit avoir le droit d&#39;annoter le document.
9. Un utilisateur doit avoir le droit d&#39;ajouter et de supprimer des filtres.

- ****** Les données en entrée, les résultats attendus et les critères de validation.**

1. Données en entrée: N/A
2. Les résultats attendus: Le filtre désiré est ajouté puis il apparaît dans le tableau.
3. Critère de validation : L&#39;utilisateur peut facilement écrire le nom d&#39;un filtre et l&#39;ajouter.

**Description de scénario 2 (sélectionner un filtre de l&#39;index central) :**

1. L&#39;utilisateur ouvre la page du document à annoter.
2. L&#39;utilisateur attend le chargement des filtres et des annotations dans le texte.
3. L&#39;utilisateur repère le bouton &quot;Add Filter&quot;, situe sur en bas du tableau de filtres.
4. L&#39;utilisateur clique sur le bouton &quot;Add Filter&quot;
5. Une fenêtre va apparaître. Une boite texte avec une boite déroulante vont être dans cette fenêtre où l&#39;utilisateur pourra écrire le nom d&#39;un nouveau filtre ou sélectionner un filtre de la liste déroulante.
6. L&#39;utilisateur sélectionne un filtre de la liste déroulante.
7. L&#39;utilisateur accepte les changements.
8. L&#39;interface graphique se rafraîchit et met à jour le tableau des filtres
9. L&#39;utilisateur vérifie que le nouveau filtre est dans le tableau des filtres

- **Contraintes liées à ce scénario :**

1. Existence d&#39;un document et d&#39;un projet auquel l&#39;utilisateur a accès.
2. Existence d&#39;un tableau de filtres avec le bouton « Add Filter » et la fenêtre d&#39;options d&#39;ajout de filtres.
3. Existence d&#39;un projet auquel le document en question fait partie.
4. Existence d&#39;un Index central de filtres pour le projet
5. Existence d&#39;un lien entre la table de filtres d&#39;un document et l&#39;index central de filtres.
6. Un utilisateur doit faire les étapes demandées de lui pour effectuer ce test. Intervention humaine.
7. Un utilisateur doit avoir accès au document.
8. Un utilisateur doit avoir le droit d&#39;annoter le document.
9. Un utilisateur doit avoir le droit d&#39;ajouter et de supprimer des filtres.

- ****** Les données en entrée, les résultats attendus et les critères de validation.**

1. Données en entrée: N/A
2. Les résultats attendus: Le filtre désiré est ajouté puis il apparaît dans le tableau.
3. Critère de validation : L&#39;utilisateur peut facilement sélectionner un filtre de l&#39;index central de filtres et l&#39;ajouter dans le tableau de ce document.

6 Test pour vérifier que l&#39;utilisateur peut supprimer un filtre du tableau de filtres.

- **Le type de test:**

Fonctionnel, on vérifie le fonctionnement d&#39;une composante.

Boîte noire, on ne regarde pas le code

- **Référence au** [**cahier des charges**](https://github.com/UQO-2018-3-INF1583/annotator/wiki):

Section4.1.4.1 : Éléments de l&#39;interface graphique des filtres

Fonction 6 : Le tableau de filtres du document doit avoir une section où un utilisateur pourra supprimer un filtre de la liste. Cette section peut ressembler à, par exemple, un bouton &quot;Delete Filter&quot; à côté de chaque filtre.

- **Les objectifs principaux:** vérifier que l&#39;utilisateur peut supprimer un filtre du tableau de filtres.

**Description de scénario 1 (défaut) :**

1. L&#39;utilisateur ouvre la page du document à annoter.
2. L&#39;utilisateur attend le chargement des filtres
3. L&#39;utilisateur repérer le bouton &quot;Delete Filter&quot;, situé sur le côté droit de chaque filtre.
4. L&#39;utilisateur supprimer un filtre du tableau en cliquant sur le bouton &quot;Delete Filter&quot;
5. La page se rafraichit
6. L&#39;utilisateur vérifier que le filtre supprimé n&#39;est pas dans le tableau.

- **Contraintes liées à ce scénario :**

1. Existence des filtres disponibles pour le document en question, dans le tableau de filtres.
2. Existence du bouton « Delete FIlter » situe à côté de chaque filtre. Et l&#39;existence de la fonctionnalité à enlever un filtre.
3. Existence d&#39;un document et d&#39;un projet auquel l&#39;utilisateur a accès.
4. Un utilisateur doit faire les étapes demandées de lui pour effectuer ce test. Intervention humaine.
5. Un utilisateur doit avoir accès au document.
6. Un utilisateur doit avoir le droit d&#39;ajouter et de supprimer des filtres.

- ****** Les données en entrée, les résultats attendus et les critères de validation.**

1. Données en entrée: N/A
2. Les résultats attendus: Le filtre désiré est supprimé puis n&#39;est pas dans le tableau.
3. Critère de validation : L&#39;utilisateur peut facilement sélectionner un filtre et le supprimer.




7 Test lors d&#39;un ajout ou d&#39;une suppression d&#39;un filtre, l&#39;interface graphique du tableau doit se mettre à jour et afficher le nouveau tableau de filtres.

- **Le type de test:**

Fonctionnel, on vérifie le fonctionnement d&#39;une composante.

Boîte noire, on ne regarde pas le code

- **Référence au** [**cahier des charges**](https://github.com/UQO-2018-3-INF1583/annotator/wiki):

Section 4.1.4.1 :  Éléments de l&#39;interface graphique des filtres

Fonction 7 :  Lors d&#39;un ajout ou d&#39;une suppression d&#39;un filtre, l&#39;interface graphique du tableau doit se mettre à jour et afficher le nouveau tableau de filtres.

- **Les objectifs principaux:**  vérifier que lorsque l&#39;utilisateur ajoute ou supprime un filtre, l&#39;interface graphique se rafraîchit et met à jour le tableau de filtres.

**Description de scénario 1 (ajouter un filtre) :**

1. L&#39;utilisateur ouvre la page du document à annoter.
2. L&#39;utilisateur attend le chargement des filtres
3. L&#39;utilisateur ajoute un filtre en cliquant sur le bouton « Add Filter » puis en écrivant un nouveau nom de filtre
4. La page se rafraîchit
5. L&#39;utilisateur vérifie que le nouveau filtre est dans le tableau de filtres.

- **Contraintes liées à ce scénario :**

1. Existence d&#39;un document et d&#39;un projet auquel l&#39;utilisateur a accès.
2. Existence d&#39;un tableau de filtres avec le bouton « Add Filter » et la fenêtre d&#39;options d&#39;ajout de filtres.
3. Existence d&#39;un projet auquel le document en question fait partie.
4. Un utilisateur doit faire les étapes demandées de lui pour effectuer ce test. Intervention humaine.
5. Un utilisateur doit avoir accès au document.
6. Un utilisateur doit avoir le droit d&#39;annoter le document.
7. Un utilisateur doit avoir le droit d&#39;ajouter et de supprimer des filtres.



- ****** Les données en entrée, les résultats attendus et les critères de validation.**

1. Données en entrée: N/A
2. Les résultats attendus: Lorsque l&#39;utilisateur ajoute un filtre, l&#39;interface graphique se rafraîchit et met à jour le tableau de filtres.
3. Critère de validation : L&#39;utilisateur peut facilement voir que le filtre est ajouté.

**Description de scénario 2 (supprimer un filtre) :**

1. L&#39;utilisateur ouvre la page du document à annoter.
2. L&#39;utilisateur attend le chargement des filtres
3. Supprimer un filtre du tableau en cliquant sur le bouton &quot;Delete Filter&quot;
4. La page se rafraichit
5. L&#39;utilisateur vérifier que le filtre supprimé n&#39;est pas dans le tableau.

- **Contraintes liées à ce scénario :**

1. Existence des filtres disponibles pour le document en question, dans le tableau de filtres.
2. Existence du bouton « Delete FIlter » situe à côté de chaque filtre. Et l&#39;existence de la fonctionnalité à enlever un filtre.
3. Existence d&#39;un document et d&#39;un projet auquel l&#39;utilisateur a accès.
4. Un utilisateur doit faire les étapes demandées de lui pour effectuer ce test. Intervention humaine.
5. Un utilisateur doit avoir accès au document.
6. Un utilisateur doit avoir le droit d&#39;ajouter et de supprimer des filtres.

- ****** Les données en entrée, les résultats attendus et les critères de validation.**

1. Données en entrée: N/A
2. Les résultats attendus: Lorsque l&#39;utilisateur supprime un filtre, l&#39;interface graphique se rafraîchit et met à jour le tableau de filtres.
3. Critère de validation : L&#39;utilisateur peut facilement voir que le filtre est supprimé.



#### **4.1.4.2 Éléments logiques des filtres**

1. Test pour vérifier que les filtres sont en état actif lors du chargement du document puis la case de ces filtres est cochée indiquant que le filtre est actif.

- **Le type de test:**

Fonctionnel, on vérifie le fonctionnement d&#39;une composante.

Boîte noire, on ne regarde pas le code

- **Référence au** [**cahier des charges**](https://github.com/UQO-2018-3-INF1583/annotator/wiki):

Section 4.1.4.2 : Éléments logiques des filtres

Fonction 1 :  Lorsque l&#39;utilisateur charge le document, au début de son travail avec celui-ci, les filtres du document doivent être en état actif (cochés) si le document possède des annotations de ces filtres. Et la case du filtre est cochée indiquant que le filtre est actif.

- **Les objectifs principaux:** Vérifier que les filtres sont en état actif lors du chargement du document puis la case de ces filtres est cochée indiquant que le filtre est actif.

**Description de scénario (défaut) :**

1.
  1. L&#39;utilisateur ouvre la page du document à annoter.
  2. Les filtres et les annotations dans le texte se chargent.
  3. L&#39;utilisateur vérifie que pour chaque genre d&#39;annotation dans le texte, le filtre correspondant est actif puis sa case est cochée.

- **Contraintes liées à ce scénario :**

1.
  1. Existence des filtres disponibles pour le document en question, dans le tableau de filtres.
  2. Existence d&#39;un document et d&#39;un projet auquel l&#39;utilisateur a accès.
  3. Existence des annotations dans le texte.
  4. Un utilisateur doit faire les étapes demandées de lui pour effectuer ce test. Intervention humaine.

- ****** Les données en entrée, les résultats attendus et les critères de validation.**

1.
  1. Données en entrée: N/A
  2. Les résultats attendus: Les filtres sont actifs puis leurs cases sont cochées lorsque l&#39;utilisateur charge le document et qu&#39;il y a des annotations de ces filtres dans le texte.
  3. Critère de validation : L&#39;utilisateur peut facilement voir que le filtre est en état actif.

2 En décochant une case, les annotations de ce genre deviennent entièrement masquées.

- **Le type de test:**

Fonctionnel, on vérifie le fonctionnement d&#39;une composante.

Boîte noire, on ne regarde pas le code

- **Référence au** [**cahier des charges**](https://github.com/UQO-2018-3-INF1583/annotator/wiki):

Section 4.1.4.1 Éléments de l&#39;interface graphique des filtres.

Fonction 2 : En décochant une case, les annotations de ce genre deviennent entièrement masquées.

- **Les objectifs principaux:** S&#39;assurer que seulement les filtres actifs vont être affichées dans le texte et non les filtres inactifs.

**Description de scénario (défaut) :**

1.
  1. L&#39;utilisateur ouvre la page du document à annoter.
  2. Les filtres et les annotations dans le texte se chargent.
  3. Repérer une annotation d&#39;un filtre X dans le texte.
  4. Faire un clic-droit sur le bouton du filtre X dans le tableau des filtres pour le désactiver.
  5. Vérifier que le texte ne possède pas d&#39;annotations de ce filtre ou de cette couleur.

- **Contraintes liées à ce scénario :**

1.
  1. Existence des filtres disponibles pour le document en question, dans le tableau de filtres.
  2. Existence d&#39;un document et d&#39;un projet auquel l&#39;utilisateur a accès.
  3. Existence des annotations dans le texte.
  4. Un utilisateur doit faire les étapes demandées de lui pour effectuer ce test. Intervention humaine.
  5. Un utilisateur doit avoir le droit d&#39;annoter le texte.

- ****** Les données en entrée, les résultats attendus et les critères de validation.**

1.
  1. Données en entrée: N/A
  2. Les résultats attendus: Lorsque l&#39;utilisateur décoche une case d&#39;un filtre dans le tableau des filtres, les annotations de ce genre vont se masquer dans le texte.
  3. Critère de validation : L&#39;utilisateur peut facilement masquer des annotations.

3 Test pour vérifier que l&#39;interface graphique met en avis l&#39;utilisateur lorsque celui-ci ajoute un filtre qui existe déjà dans l&#39;index central des filtres d&#39;un projet.

- **Le type de test:**

Fonctionnel, on vérifie le fonctionnement d&#39;une composante.

Boîte noire, on ne regarde pas le code

- **Référence au** [**cahier des charges**](https://github.com/UQO-2018-3-INF1583/annotator/wiki):

4.1.4.2 Éléments logiques des filtres

Fonction 3 :  Le tableau de filtres d&#39;un document doit communiquer avec l&#39;index central de filtres et mettre en avis l&#39;utilisateur si celui-ci crée un nouveau filtre qui existe déjà dans l&#39;index central de filtres du projet.

- **Les objectifs principaux:** vérifier que l&#39;interface graphique met en avis l&#39;utilisateur lorsque celui-ci ajoute un filtre qui existe déjà dans l&#39;index central des filtres d&#39;un projet.

**Description de scénario (défaut) :**

1.
  1. L&#39;utilisateur ouvre la page du document à annoter.
  2. Les filtres et les annotations dans le texte se chargent.
  3. L&#39;utilisateur clique sur le bouton &quot;Add Filter&quot;
  4. L&#39;utilisateur écrit le nom d&#39;un filtre qui existe déjà
  5. L&#39;interface va donner un message: &quot;le filtre existe déjà dans l&#39;index central&quot;

- **Contraintes liées à ce scénario :**

1.
  1. Existence d&#39;un document et d&#39;un projet auquel l&#39;utilisateur a accès.
  2. Existence d&#39;un tableau de filtres avec le bouton « Add Filter » et la fenêtre d&#39;options d&#39;ajout de filtres.
  3. Existence d&#39;un projet auquel le document en question fait partie.
  4. Existence d&#39;un Index central de filtres pour le projet
  5. Existence d&#39;un lien entre la table de filtres d&#39;un document et l&#39;index central de filtres.
  6. Existence d&#39;un mécanisme de notification d&#39;usager correspondant.
  7. Un utilisateur doit faire les étapes demandées de lui pour effectuer ce test. Intervention humaine.
  8. Un utilisateur doit avoir accès au document.
  9. Un utilisateur doit avoir le droit d&#39;ajouter et de supprimer des filtres.

- ****** Les données en entrée, les résultats attendus et les critères de validation.**

1.
  1. Données en entrée: N/A
  2. Les résultats attendus: Lorsque l&#39;utilisateur ajoute un filtre dont le nom existe déjà celui-ci est mis au courant par un message.
  3. Critère de validation : L&#39;utilisateur peut facilement voir le message.



**Test pour le code écrit au devoir 3 :**

Test 1 Le filtrage des annotations dans l&#39;interface graphique

- **Le type de test:**

Fonctionnel, on vérifie le fonctionnement d&#39;une composante.

Boîte noire, on ne regarde pas le code

- **Référence au** [**cahier des charges**](https://github.com/UQO-2018-3-INF1583/annotator/wiki):

Section 4.1.4.1 Éléments de l&#39;interface graphique des filtres.

Fonction 2 : En décochant une case, les annotations de ce genre deviennent entièrement masquées.

- **Les objectifs principaux:** S&#39;assurer qu&#39;en cliquant sur un bouton d&#39;un filtre ou mot-clé spécifique on peut voir ou cacher tous les sections annotées par ce mot-clé.

**Description de scénario :**

| **Étape** | **Point de contrôle?** | **Action** | **Valeurs à saisir** | **Valeurs attendues** |
| --- | --- | --- | --- | --- |
| 1 | Oui | Effectuer un clic sur un mot-clé activé dans l&#39;interface graphique |   | Vérification que les segments du texte annotés par ce mot-clé sont cachées |
| 2 | Oui | Effectuer un clic sur un mot-clé désactivé dans l&#39;interface graphique |   | Vérification que les segments du texte annotés par ce mot-clé sont visibles |

- **Contraintes liées à ce scénario :**

1. Existence des filtres disponibles pour le document en question, dans le tableau de filtres.
2. Existence d&#39;un document et d&#39;un projet auquel l&#39;utilisateur a accès.
3. Existence des annotations dans le texte.
4. Un utilisateur doit faire les étapes demandées de lui pour effectuer ce test. Intervention humaine.
5. Un utilisateur doit avoir le droit d&#39;annoter le texte.

- ****** Les données en entrée, les résultats attendus et les critères de validation.**

1. Données en entrée: N/A
2. Les résultats attendus: Lorsque l&#39;utilisateur décoche une case d&#39;un filtre dans le tableau des filtres, les annotations de ce genre vont se masquer dans le texte. Et lorsqu&#39;il coche une case les annotations vont se rendre visibles.
3. Critère de validation : L&#39;utilisateur peut facilement masquer ou rendre visible les annotations.