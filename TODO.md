* Ajouter le fichier geogebra dans la vue !!!!!!
* Faire en sorte que la configuration soit clair ! Un fichier config.h ça serait pas du luxe !
* Les courbes d'accélérations sont à appliquer sur les sorties des régulateur de vitesse et angle individuellement et avant mixage vers les contrôleurs en vitesse en dessous.
* Ajouter une target dans le makefile pour flasher la code via openocd 
* Le buffer circulaire de commande ne semble pas threadsafe, utiliser un service de chibiOS semble une bonne idée...
* Voir si une configuration dans un fichier texte sauvegardé sur la mémoire interne de la carte est possible (de la même manière qu'on le faisait sur l'ancienne asserv sur la mbed )
* Faire une passage sur le nommage des variable ( avec les unités précisés)
* Rajouter les consignes sauvagement supprimés dans le consignManager pour gerer, entre autre, l'arret d'urgence ^^'
* Intégrer le même protocole de communication utilisé précédemment entre la carte et la raspberry.
* Commenter .... 
* Faire des pages wiki pour expliquer la gestion de la consigne enchaîné, l'archi du contrôleur 
* Voir si plusieurs set de coefficients seraient utiles en fonction de la vitesse demandé (ou actuelle?)
