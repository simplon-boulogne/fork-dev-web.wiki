#Semaine 5

##Objectifs

Découverte approfondie de Javascript
Mise à niveau sur l'algorithmie (conditions, boucles)

###Dessins 2D avec Canvas

[Lien vers le diaporama de présentation](http://boulogne.simplon.co/wp-content/uploads/2015/12/Tutoriel-HTML5JS-Canvas-partie-1.pdf)

####Qu'est-ce que Canvas ?

Il s'agit d'un espace de pixels prédéfinit dans le html et initialement transparent. Cela fonctionne en symbiose avec du code JavaScript pour réaliser un bon nombre de fonctions graphiques directement dans notre page.
Canvas permet donc la création de dessins 2D voir 3D (mais pour l'instant nous allons rester sur un tutoriel 2D) directement dans le navigateur, allant du simple tracé jusqu’à des animations. 

####Initialisation HTML

Tout d'abord nous allons initialiser notre code html permettant de définir où notre canvas sera situé.

`<canvas id="mon_canvas" width="350" height="350">  
Texte alternatif pour les navigateurs ne supportant pas Canvas  
</canvas>`

Nous pouvons voir que nous définissons un id et une largeur et une hauteur. Canvas est un élément HTML5.

####Initialisation JavaScript

Canvas est définit dans la structure HTML mais tout le reste se passe du côté JavaScript !
En effet, on accède à l'élément canvas grâce à ce que l’on a vu pour la navigation dans le DOM...

`document.getElementById("");`

####Définir le contexte canvas

Définir le contexte (2d ou 3d) sert à expliciter quel contexte de dessin nous allons utiliser pour l’élément que l’on a sélectionné. Il permet également de préciser au JavaScript quelles fonctions il sera en droit d’utiliser.

Exemple

`<script type="text/javascript">`  
  `var c = document.getElementById("mon_canvas");`  
  `var ctx = c.getContext("2d");`  
  `// Le reste du script ici...`  
`</script>`

