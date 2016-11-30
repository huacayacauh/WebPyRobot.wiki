# Informations générales
Nom du projet: WebPyRobot

Présentation :
- WebPyRobot est un jeu de type “bac à sable” (sandbox) dont le but est de faire affronter son IA (Intelligence Artificielle) contrôlant un tank contre l’IA d’un autre joueur. 
Le gagnant de la partie est celui dont le tank est encore en vie à la fin de l’affrontement.
- WebPyRobot se présente sous la forme d’un site web. Chaque utilisateur possède un compte pour pouvoir sauvegarder ses IA. 
- L’objectif du projet WebPyRobot est d’apprendre aux personnes voulant s’initier à la programmation à développer avec des outils simple une Intelligence artificiel. Il met en place une plateforme web complète permettant l’initiation, l’explication et la pratique de la programmation pour tout le monde possédant uniquement un périphérique permettant de naviguer sur le web.

Auteurs :
- [Michaël GILETA](mailto:michael.gileta@etu.univ-amu.fr)
- [Mickaël BERNARDINI](mailto:mickael.bernardini@etu.univ-amu.fr)
- [Yohan ROUX](mailto:yohan.roux@etu.univ-amu.fr)
- [Sylvain DE BARROS](mailto:sylvain.debarros@etu.univ-amu.fr)

Encadrants:
- Pablo ARRIGHI
- Stefano FACCHINI

#Informations techniques
## Installation
Installer sur la machine : 
- Python 3
- Pip 3

Récupérer le code directement depuis github :
```
git clone https://github.com/Xawirses/WebPyRobot.git
cd WebPyRobot
```
Installer les dépendences nécessaire au projet :
```
./WebPyRobot/init.sh
```
Lancer le serveur :
```
./WebPyRobot/init.sh
```
Créer un SuperUser SQL :
```
./manage.py createsuperuser
```

## Manuel d'utilisation
# Utilisation de Base
1. S'inscrire
2. Se connecter
3. Aller dans Editeur et coder son IA en Python
4. Pour les fonctions popre au jeu, aller dans Aide > Documentation 
5. Tester son IA si besoin
6. Sur la page d'accueil cliquer sur Battle pour lancer un combat
7. Si votre IA est près à vous rapporter de l'argent, activer l'Agression mode pour combattre pendant votre absence.

# Améliorer son Tank
1. Dans la Boutique avec l'argent gagner en combattant acheter des équipements pour les tanks
2. Dans Inventaire modifier l'équipement de votre tank

### Structure
- /Mock-Up - Design HTML/CSS/JS du site
- /WebPyRobot - Dossier du serveur web Django
- /WebPyRobot/WebPyRobot - Dossier des configs de Django
- /WebPyRobot/backend - Dossier possédant les pages et les intéraction
- /WebPyRobot/init.sh - Permet d'initialiser django pour le projet
- /WebPyRobot/manage.py - Permet de lancer des commandes Django
- /WebPyRobot/run.sh - Permet de lancer le serveur web

### TODO
- Gestion Arbre de compétences
- Tutoriel
- Arbre de Recherche
- System Exp tank (level)
- Notification combat
- Galerie d'images items
- Historique combat

##Thechnologie/Software utilisé:
- Python, HTML, CSS, JavaScript, JQuery, SQLite
- Pip, Django, Pillow, CodeMirror, Materialize, ExCanvas
- Trello, Balsamiq Mockup, StarUML