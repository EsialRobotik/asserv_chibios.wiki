# Prio
* ~~Refactor le commandMananger  ( pour avoir plusieurs types de goto simple facilement )~~
   * Très frais, mais semble ok !
* ~~Ajouter un goto nostop qui ralenti bcp mais ne s'arrète pas ( Vmax dépend de l'erreur d'angle ? )~~
   * Très frais, mais semble ok !
* Ajouter la compensation de la taille des codeuses avec la méthode auto pour la mesurer ( voir https://cvra.ch/robot-software/howto/calibrate-odometry/ + https://github.com/VRAC-team/la-maxi-liste-ressources-eurobot/blob/master/odometrie/RCVA-Conseils_theoriques_pour_Eurobot.pdf ) => Pas concluant pour le moment !
* ~~Dans le commandManager, fixer le TODO avec le bug~~
* ~~Command goto back + set X/Y/theta + command low Speed + Couper Regu angle ou distance~~
* ~~Enlever le robot par defaut !!!!~~
* ~~Tenter de faire des PD pour les régus de distance/cap ou rajouter un subset PI pour basses vitesses~~
  * ~~Les PD ne risquent pas de perturber les goto nostop ?~~
    * Les PD c'est bofbof, pas facile à régler et la décélération marche pas très bien
  * ~~Théoriquement les PI adaptatifs doivent être mieux ( toute consigne même basse vitesses est atteignable ), mais est-ce possible avec estimateur de vitesse actuel ?~~
    * Les PI adaptatifs c'est très bien ! C'est pas si dur à régler, mais il ne faut descendre la frequence d'asserv pour avoir une estimation de vitesse correcte à faible vitesse 
* ~~Tester l'arret d'urgence + Tester version avec consigne vitesse nulle !~~
* ~~Inverser la logique de compil => compil par defaut = compil en version fonctionne pour la coupe~~
* Faire une passage sur le nommage des variable ( avec les unités précisés)
* ~~Mettre en conf la V2 des goto enchainé~~
* ~~Mettre les PI adaptatif dans une branche feature~~ 
   * ~~ou interface avec plusieurs classes possible plutôt...~~
* ~~Renommer la classe slopeFilter + la spliter en 2 versions~~

# Non prio
* Inclure drivers slave I2C dans chibiOS : http://www.chibios.com/forum/viewtopic.php?t=3544
* ~~Avoir un comptage en différentiel des ticks codeurs ( pour pouvoir avoir le compte total dans le shell )~~
* ~~Ajouter le fichier geogebra dans la vue !!!!!!~~ 
  * un peu plus de précisions dans le fichier ça serait bien :)
* ~~Faire en sorte que la configuration soit clair ! Un fichier config.h ça serait pas du luxe !~~ 
  * Y'a du mieux, chaque instance son main, y'a qu'a recopier l'existant...
* ~~Les courbes d'accélérations sont à appliquer sur les sorties des régulateur de vitesse et angle individuellement et avant mixage vers les contrôleurs en vitesse en dessous.~~
  * ~~a tester néanmoins~~
  * ~~OK! Reste à determiner s'il ne faudrait pas que cela s'applique uniquement à l'accélération ( et laisser le régu proportionnel se débrouiller pour la décélération )~~  => Ca semble satisfaisant 
* ~~Ajouter une target dans le makefile pour flasher la code via openocd~~
* ~~Le buffer circulaire de commande ne semble pas threadsafe, utiliser un service de chibiOS semble une bonne idée...~~
   * ~~En fait, il n'y a pas vraiment de service chibios qui semble convenir. Il faudrait trouver un ring buffer lock free...~~
   * En fait, il est thread safe si y'a 1 producteur et 1 consommateur ( ce qui est le cas )
* ~~Voir si une configuration dans un fichier texte sauvegardé sur la mémoire interne de la carte est possible (de la même manière qu'on le faisait sur l'ancienne asserv sur la mbed )~~
  * Ce n'est pas possible de la même manière, voir réponse ici : https://os.mbed.com/questions/81309/How-to-use-file-systems-to-create-LocalF/
* ~~Rajouter les consignes sauvagement supprimés dans le consignManager pour gerer, entre autre, l'arret d'urgence ^^'~~
  * Fait, mais à tester !
* ~~Intégrer le même protocole de communication utilisé précédemment entre la carte et la raspberry.~~
* Commenter .... 
* ~~Faire des pages wiki pour expliquer la gestion de la consigne enchaîné, l'archi du contrôleur~~
  * Peut être faire des laïus sur les différentes configurations
* ~~Voir si plusieurs set de coefficients seraient utiles en fonction de la vitesse demandé (ou actuelle?)~~
  * Done, mais il faudrait tester ...
* ~~Ajouter le réglage des pentes dans le control panel~~