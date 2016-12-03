##Technologie utilisé 


L’animation est faite dans un canva en javascript. 


###Le canvas 


Le canvas est une des nombreuses nouvelles possibilités offertes par HTML5. 
Il offre la possibilité de dessiner (carrés, rectangles, droites, texte, ronds, images ...) via du code JavaScript.


Pour nos utilisateurs sur internet explorer qui ne connaisse pas le canva nous utilisons une librairie “excanvas.js” disponible sur à l’adresse suivante 
https://github.com/arv/explorercanvasa


##Arboressence 

* js
* js/classes
* maps
* sprites
* tilesets


###JS
Dans le dossier js/classes se trouve les codes javascript qui représentent des éléments du jeux comme les joueurs la map et définissent comment ils doivent être chargées et dessiner.
Dans le dossier js se trouve le code mainAnimation.js qui permet de coordonner ce que doivent faire tous nos élement et ou il se place. 


###Tileset 
     Le dossier tileset contient toutes nos images tileset. Un tileset est une sorte de collage d’image de taille 32/32 la taille est défini dans le fichier Map.js situé dans /js/classes. 


###Maps 

-Dans le dossier maps se trouve les différentes map au format Json. 
Chaque fichier map doit avoir 2 champs “"tileset" :” et ”"ground" :” 
Le champ tileset sert à définir le fichier situé dans tileset à utiliser pour le terrain  
Le champ ground est une matrice qui sert à définir plusieur éléments
-Premièrement la taille de la map en largeur et hauteur  pour définir la largeur de la map nous prenom la taille du premier tableau situé dans la première case 
Pour définir la hauteur de la map nous prenom la taille du tableau ground 
      -Dans un second temps il définit aussi quel parti du tileset utilisé. Il s’agit du dessin de la map. 


###Sprites


Les sprites correspond au image qui sont utilisés par nos élément du jeux.
Nos animations pour s'exécuter utilise 8 images par mouvements. 
Par défaut nous avons mis en premier l’animation pour monter en premier, l’animation pour aller à droite en deuxième, l’animation pour aller en bas en troisième, puis en dernier l’animation pour aller à gauche.
Nous avons défini ses différents états dans le fichier js/classe/Players.js avec la variable STATE 
 


##MainAnimation.js


Le fichier MainAnimation.js est le plus important des fichiers il se charge de recevoir l’animation reçut renvoyer par le serveur qui est une string au format suivant.


[[QuelJoueur ,QuelAnimation ,QuelCaseEnX ,QuelCaseEnY],[QuelJoueur ,QuelAnimation ,QuelCaseEnX ,QuelCaseEnY]....]
 
QuelJoueur est un entier qui vaut soit 0 soit 1 qui représente quel joueur effectue l’action. 


QuelAnimation est une string qui peut valoir :
moveDown
     Si le joueur doit descendre d’une case 
moveUp
    Si le joueur doit monter d’une case 
moveLeft
    Si le joueur doit se déplacer sur la gauche d’une case 
moveRight
    Si le joueur doit se déplacer sur la droite  d’une case 
Shoot
     Si le joueur tire sur une case  
endTurn
   Si un des joueurs à terminer son tour
dead
  Si le joueur est mort 


QuelCaseEnX ,QuelCaseEnY sont des entiers qui servent à définir quel case sont la cible des actions utilisé notamment dans shoot. 




Ce fichier calcul aussi la taille que doit prendre la map et les éléments en fonction de la taille de la fenêtre de l’utilisateur pour cela il défini une réduction à appliquer à tous les éléments. Cette réduction est calculée dans la variable contrainte. 


Ce fichier défini aussi en combien de temps notre map est rechargée et tout les combiens nous avançons dans l'animation de nos joueur. Par défaut notre map se recharge toute les 60 microsecondes et l’animation avance toute les 400 microseconde. 




##Différentes classes déjà créer 


Comme fichier situer dans /js/classes nous avons créer 3 types d’affichages 


###Players.js
Ce fichier représente un tank 
Il défini les méthode move shoot, dead et draw 
-Draw sera appelé dans le fichier map et défini comment notre personnage doit se dessiner selon son état actuel. 
-Dead  sert à faire passer notre personnage en état de mort 
-Shoot  sert à faire passer notre personnage en état de tir 
-Move sert à faire passer notre personnage en état de mouvement


###Map.js
Ce fichier représente la map 
Il possède plusieur tableau d’élément à afficher ici nous avons les joueurs les balles si il y a un tir et les oiseaux. Si nous voulons voir un élément sur notre map nous devons l’ajouter dans le tableau correspondant 
Pour cela il possède 3 méthodes addPlayer,addBird,addBullet
Une fois qu'un joueur une balle ou un oiseau a fini son animation est dois disparaître sa méthode draw dois renvoyer false et notre map l’enlèvera de son tableau d’élément à afficher. 

###Bullet.js
Ce fichier représente une balle tirée par un char
Il gère aussi l’animation du tank qu’il touche. 


###Bird.js
Ce fichier représente un oiseau. 
L’oiseau a juste un burt décoratif et passe uniquement sur la map puis disparait.






 
 


 
 










