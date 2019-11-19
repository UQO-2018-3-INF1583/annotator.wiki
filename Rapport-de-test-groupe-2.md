# 2) Test pour vérifier qu'en décochant une case, les annotations de ce genre deviennent entièrement masquées.
### Objectif: S'assurer que seulement les filtes actifs vont être affichés dans le texte (filtres que l'on a coché) et non les filtres inactifs (ceux qu'on a décoché)

1) Pour ce test il faut ouvrir la page du document que l'on veut annoter en cliquant sur le view.

<a href="https://ibb.co/w4XM2t0"><img src="https://i.ibb.co/RcmzJ8v/premiere-photo-dev-sys.png" alt="premiere-photo-dev-sys" border="0"></a>)

2) Par la suite, on regarde si les filtres et les annotations dans le texte se chargent. (on peut voir les filtres à droite de l'image et les annotations dans le texte)

<a href="https://ibb.co/9YqRxQ2"><img src="https://i.ibb.co/bdrp4cL/dexieme-photo-dev-sys.png" alt="dexieme-photo-dev-sys" border="0"></a>)

3) On repère des annotations d'un filtre X dans le texte que l'on voudrait ne plus voir. (comme par exemple les annotations du filtre Symptom, que l'on peut voir dans l'image ci-dessus)

4) On fait clic gauche sur la case du filtre des annotations que l'on veut enlever du texte. (dans cet exemple on a choisi Symptom)
<a href="https://imgbb.com/"><img src="https://i.ibb.co/qdrzmZr/troisieme-photo-dev-sys.png" alt="troisieme-photo-dev-sys" border="0"></a>)

5) La dernière étape consiste à vérifier que toutes les annotations du type Symptom ont bel et bien disparu du texte.
<a href="https://ibb.co/M2b0YV9"><img src="https://i.ibb.co/TvZ3V8r/quatrieme-photo-dev-sys.png" alt="quatrieme-photo-dev-sys" border="0"></a>
<a href="https://ibb.co/7Y51mRG"><img src="https://i.ibb.co/xC07TfM/cinquieme-photo-dev-sys.png" alt="cinquieme-photo-dev-sys" border="0"></a>

On peut voir que tout semble fonctionner comme il se devrait, selon le plan de test établi au devoir 4.

# 2) Test pour vérifier que l'utilisateur peut ajouter ou supprimer des annotations dans le texte.
## Scénario 3 (Supprimer une annotation) :

1) L'utilisateur ouvre la page du document à annoter.
<a href="https://ibb.co/w4XM2t0"><img src="https://i.ibb.co/RcmzJ8v/premiere-photo-dev-sys.png" alt="premiere-photo-dev-sys" border="0"></a>)

2) Les filtres et les annotations se chargent.
<a href="https://ibb.co/9YqRxQ2"><img src="https://i.ibb.co/bdrp4cL/dexieme-photo-dev-sys.png" alt="dexieme-photo-dev-sys" border="0"></a>)

3) L'utilisateur double-clique sur l'étiquette d'une annotation.
<a href="https://ibb.co/RCtnMMR"><img src="https://i.ibb.co/64Ghppj/sixieme-photo-dev-sys.png" alt="sixieme-photo-dev-sys" border="0"></a>

4) La fenêtre de gestion d'annotations de services s'ouvre.
<a href="https://imgbb.com/"><img src="https://i.ibb.co/ygNctrj/septieme-photo-dev-sys.png" alt="septieme-photo-dev-sys" border="0"></a>

5) L'utilisateur clique sur le bouton << Delete>> 
<a href="https://imgbb.com/"><img src="https://i.ibb.co/B3vPMYK/huitieme-photo-dev-sys.png" alt="huitieme-photo-dev-sys" border="0"></a>

6) L'étiquette de l'annotation va disparaitre au-dessus du segment annoté, si c'est une annotation de type entité, le texte va se dé-colorier aussi.
<a href="https://ibb.co/xzqxG5W"><img src="https://i.ibb.co/2c3GPKx/neuvieme-photo-dev-sys.png" alt="neuvieme-photo-dev-sys" border="0"></a>


# Scénario 1 : Ajouter une annotation

1) L'utilisateur ouvre la page du document à annoter.
<a href="https://ibb.co/w4XM2t0"><img src="https://i.ibb.co/RcmzJ8v/premiere-photo-dev-sys.png" alt="premiere-photo-dev-sys" border="0"></a>)

2) Les filtres et les annotations se chargent.
<a href="https://ibb.co/9YqRxQ2"><img src="https://i.ibb.co/bdrp4cL/dexieme-photo-dev-sys.png" alt="dexieme-photo-dev-sys" border="0"></a>)

3) L'utilisateur sélectionne le texte à annoter (standard dummy) et la boite de dialogue pour créer une nouvelle annotation s'ouvre.
<a href="https://imgbb.com/"><img src="https://i.ibb.co/XsrSm0k/APRES-3.png" alt="APRES-3" border="0"></a>


4) On choisi le type d'annotation qu'on désire attribuer à notre texte et on valide.
<a href="https://imgbb.com/"><img src="https://i.ibb.co/xSV6dZj/APRES-4.png" alt="APRES-4" border="0"></a>

5) On va voir une nouvelle annotation apparaitre.
<a href="https://imgbb.com/"><img src="https://i.ibb.co/HCjqygP/APRES-5.png" alt="APRES-5" border="0"></a>

