### 4.1.4 Filtrer des annotations <a name="43-filtrer-des-annotations-"></a>

Cette section spécifie le fonctionnement des filtres disponibles dans l'interface d'édition d'un document.
Afin de faciliter la revue et le visionnement des annotations, des options de filtrage devront être offertes aux annotateurs et lecteurs.


À droite, dans l'écran se trouve les filtres offerts pour le document ouvert, soit les entités, les relations et les événements. Ce sont les mots-clés, les types ou les concepts d'annotations qui sont utilisées pour filtrer le texte.

#### 4.1.4.1 Éléments de l'interface graphique des filtres <a name="4.3.1"></a>

1.  Le tableau de filtres se trouve à droite de l'écran puis offre une liste de filtres disponibles pour le document en question. 

2. Quand un utilisateur supprime la dernière annotation d'un certain type, le tableau de filtres doit se mettre à jour et décocher le filtre de cette annotation dans le tableau de filtres de ce document.

3. Lors d'un ajout ou d'une suppression d'une type d'annotation (entité ou évènement) par l'administrateur, l'interface graphique du tableau doit se mettre à jour et afficher le nouveau tableau de filtres.


![Implémentation des filtres dans l'interface](https://i.imgur.com/OOq8bqs.jpg)

#### 4.1.4.2 Éléments logiques des filtres<a name="4.3.2"></a>

1. Lorsque l’utilisateur charge le document, au début de son travail avec celui-ci, les filtres du document doivent être en état actif si le document possède des annotations de ces filtres. Et la case du filtre est cochée indiquant que le filtre est actif. 

2. Les filtres vont masquer ou montrer seulement leurs annotations respectives lorsque l'utilisateur va les cocher ou décocher.

#### 4.1.4.3 Logique de sélection <a name="4.3.2"></a>

Pour afficher une relation, il faut avoir coché le type des deux entités de la relation, ainsi que le type de la relation elle-même.

### 4.1.5 Fonctions de l'interface graphique pour l’édition des annotations  <a name="4.1.5"></a>

Cette section spécifie le fonctionnement des outils d'annotation disponibles dans l'interface d'édition d'un document. Afin de faciliter l'ajout et la revue des annotations. 

1. La fenêtre de gestion d'annotations s'affiche lorsque l'utilisateur sélectionne un segment de texte. La fenêtre montre les données de collections du document et du projet. Les données de collections sont les types d'annotations que l'utilisateur peut utiliser pour annoter le document. Les types d'annotations se catégorisent en des entités ou des évènements. Les évènements sont les relations entre deux entités. Et plusieurs annotations dans le texte peuvent faire partie du même type d'annotation. Dans la fenêtre on peut voir la liste de types d'annotations d'entités et la liste de types d'annotations d'évènements.

2. L'utilisateur pourra annoter le texte en sélectionnant un segment du texte. Si le segment de texte n'est pas déjà annoté, l'utilisateur pourra choisir le type d'annotation d'entité puis annoter le segment. Si le segment est déjà annoté l'utilisateur pourra enlever l'annotation ou mettre une annotation d'évènement entre deux entités.

3. Lorsque l'utilisateur veut annoter un segment de texte, pas annoté, il le sélectionne, la fenêtre de gestion d’annotations va apparaitre. Et l’utilisateur va choisir le type d’annotation d’entité à mettre sur le segment. Le segment de texte va ensuite, prendre la couleur du type de l'annotation de la fenêtre des gestions d'annotations. Et une étiquette désignant le nom de l'annotation va apparaitre au-dessus du segment de texte annoté.

4. Lorsque l'utilisateur veut créer des évènements entre deux entités, il sélectionne une annotation entité, la fenêtre de gestion d'annotations va apparaitre. Et l'utilisateur pourra choisir quelle annotation d'évènement mettre sur cette annotation d'entité. Une étiquette désignant le nom de l'évènement va apparaitre au-dessus de cette annotation entité. L'utilisateur va pouvoir répéter cette action pour mettre d'autres annotations d'entités dans cet évènement. Ainsi l'utilisateur pourra catégoriser plusieurs annotations d'entités ensembles et créer des relations.

5. Lorsque l'utilisateur va vouloir supprimer une annotation, il la sélectionne, la fenêtre de gestion d'annotations va apparaitre. Et en cliquant sur le bouton "Delete" l'annotation va s'enlever, la couleur de cette annotation va s'enlever du texte et l'étiquette de cette annotation va s'enlever aussi.

6. L'utilisateur peut faire des liens entre deux segments de texte annotés avec des flèches. En cliquant sur un segment avec la souris puis en déplaçant le curseur vers un autre segment de texte annoté, une flèche va apparaitre. Et lorsque le bout de la flèche va toucher l'étiquette de l'autre annotation, la flèche va se stabiliser et créer une relation entre ces deux segments.