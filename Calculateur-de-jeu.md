# Que ce passe t'il lorsque l'on clique sur Battle ?
Deux emplacements: _/WebPyRobot/backend/views.py_ et _/WebPyRobot/backend/game/*_

## La Vue
Dans le fichier _views.py_ de l'application _backend_ ce trouve la fonction `fight`. C'est ici que tout commence.

Pour commencer cette fonction commence par trouver un adversaire de manière aléatoire grâce à `random`.
(Donc avant de tester les combats assurez-vous d'avoir au minimum deux joueurs.)
Une fois les deux utilisateurs sélectionnés, on récupère leurs informations (ia et tank). On crée l'objet `Game` qui va effectué le vrai travail. On augmente les finances des deux joueurs peu importe l'issue du combat car on est gentils.

## Le Calcul
Le cœur du calcul: `Game`.

`Game` représente un module Python à part entière. On pourrait tout fait sortir le module du contexte et l'exécuter individuellement. Un module Python est représenté par la présence du fichier vide nommé \_\_init\_\_.py .  
Nous avons choisi de représenter le jeu en deux classes: `Game` et `Robot`. 

### La classe Robot
Cette classe possède les méthodes simples d’accès et d’écriture sur les divers attributs d'un tank (vie, mouvement, portée, etc.). Ces méthodes sont destinées à être utilisables seulement par le calculateur.

### La classe Game
La classe Game représente l'état du jeu (positions, tours, ...) et fournit les méthodes à l'utilisateur.

Ici reposent les différentes méthodes que peut utiliser le joueur dans son programme de jeux. On retrouve notamment les opérations de récupération des positions du joueur et de l'ennemie, ainsi que les données relatives au tank. Mais surtout deux méthodes essentielles `moveTank` qui permet de déplacer son tank et `shoot` qui permet de tirer sur l'ennemie. Ces deux méthodes répertorient les actions des joueurs dans le tableau `result`, ce qui permet de pouvoir générer un affichage graphique du combat.

La méthode `run` fait office de lancement principal. Elle va faire tourner séquentiellement les intelligences artificielles des joueurs 100 fois avant de retourner l'issue du combat sous forme d'un tableau d'actions individuelles. Le tableau est de forme suivante: `[[\<IDJoueur\>, \<Action\>, X, Y], ...]  
On retrouve plusieurs \<Action\> : moveLeft, moveRight, moveUp, moveDown, shoot, dead, endTurn

### Interprétation du python utilisateur
Tout le principe d'interprétation d'un code Joueur est basé sur le principe: **Qui mieux que Python pour exécuter du Python ?**  
Pour ce faire l'on fait appel à la fonction `exec` de python qui permet d'interpréter du code à la volée.

## Pour aller plus loin
Dans un monde naïf ce raisonnement est gagnant. Vous l'aurez comprit, le programme repose sur une entrée utilisateur ce qui n'est pas sans risques (#nevertrustuserinput). Malheureusement les limites temporelles du projets nous ont limitées dans la création d'une analyse complète du code utilisateur. Pour une future version, il faudrait s'assurer que l'utilisateur ne crée pas boucle infinie ou n'essaie de nuire au fonctionnement du serveur. Effectivement l'utilisateur à actuellement le droit de saisir du code python valide ! Une surcharge des méthodes problématiques est nécessaire comme pour la fonction `exit` qui à été surchargée localement.

