# Avant propos

Pour commencer à régler, il faut avoir un robot minimal. A savoir, vos moteurs avec la carte de puissance qui va bien, des roues codeuses et une source d'énergie ( de préférence la batterie que vous allez utiliser dans le robot).  Le tout doit être relié correctement et fonctionnel ( via l'interface Encoders on récupere des ticks si on bouge une roue codeuse, et une consigne via l'inteface MotorController doit faire bouger les moteurs ).
Par ailleurs, vous devez avoir une compréhension minimale du fonctionnement de l'asservissement en polaire d'un robot.

Si tout ce qui est mentionné dans le paragraphe précédent vous est inconnu..... Passez votre chemin :)

Ensuite, on commence par définir un sens pour le robot. Simplement, définir où est l'avant ( et donc à fortiori, où est à la droite et la gauche )


# Réglage du sens des encodeurs 

__Information dans plotjuggler__ : raw_encoder/left & raw_encodeur_right

Tout d'abord, régler les inversions dans votre classe encodeur pour que le codeur **droit** bouge dans plotjuggler lorsque vous faites tourner le codeur **droit** (respectivement pour le gauche).
Ensuite, vérifiez que lorsque vous faites avancer le robot vers l'avant, les ticks des codeurs sont positifs. 

Exemple:
![](https://github.com/EsialRobotik/asserv_nucleo/raw/master/misc/images_wiki/encodeur_ko.png)
Ici, les 2 codeurs sont dans le mauvais sens.

![](https://raw.githubusercontent.com/EsialRobotik/asserv_nucleo/master/misc/images_wiki/encodeur_ko2.png)
Ici le codeur gauche est dans le mauvais sens.

![](https://raw.githubusercontent.com/EsialRobotik/asserv_nucleo/master/misc/images_wiki/encodeur_ok.png)
Ici c'est ok !

# Réglage du sens des moteurs

Tout d'abord, surélevez votre robot pour qu'il ne s'enfuie pas :)
Ensuite, on va désactiver la sortie de la boucle d'asservissement aux moteurs avec la commande:
``` bash
asserv enablemotor 0
```
Puis, on demande au moteur droit d'avancer avec la commande:
``` bash
asserv motorspeed r 10
```

Si c'est le mauvais moteur qui tourne, on si le sens est mauvais, on fait les modifications nécessaires. 


# Réglage des constances physiques

Il vous faut simplement spécifier : 
 * ENCODERS_WHEELS_RADIUS_MM : le rayon de vos roues codeuses
 * ENCODERS_WHEELS_DISTANCE_MM : distance entre les 2 roues codeuses
 * ENCODERS_TICKS_BY_TURN : nombre de ticks par tour de vos encodeurs.

Par ailleurs, la valeur MAX_SPEED_MM_PER_SEC permet de donner la vitesse maximale atteignable pour votre robot. Cette vitesse s'applique pour les 2 régulateurs de vitesses, vous pouvez donc donner la vitesse max réelle de votre robot ( vous pouvez le déterminer en envoyant la commande de vitesse max aux 2 moteurs et regarder le résultat dans plotjuggler. Mais faites gaffes :) ).
Surtout, la valeur de  MAX_SPEED_MM_PER_SEC doit être une vitesse **atteignable** ! 

