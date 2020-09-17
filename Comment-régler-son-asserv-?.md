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

# Réglage des régulateurs en vitesses

Chaque roue est asservie en vitesse via des PI et peuvent être réglé à peut-prêt indépendamment. Pour cela, on utilise le clickodrome dans plotjuggler pour régler les coeffs PI, envoyer des consignes de vitesses et visualiser les résultats sur les courbes. 

>>>  Screenshot exemple commande + resultat <<<<

Notez bien que : 
  * l'accélération n'est pas limité, ce qui nous intéresse ici c'est si l'asserv va rapidement à la vitesse demandée et y reste sans osciller. 
  * Testez que vos réglages fonctionnent pour toutes les vitesses possibles. Ie: a vitesse max, a 80%, a 50%, a 20% et aussi à une vitesse basse raisonnable.
  * Envoyez une consigne de vitesse sur une durée assez longue pour être sur que vos réglages arrivent à tenir la vitesse (1500ms ~ 2000ms c'est bien)
  * Pour régler votre PI, vous pouvez d'abord régler Kp pour avoir un comportement grosse masse puis régler Ki pour minimiser le temps de réponse et l'erreur statique. Cette méthode entraine un Kp grand et un Ki faible. Mais des fois, un Ki grand et un Kp faible marche mieux, il faut tester !


Une fois les 2 Pi réglés, on demande la même consigne de vitesse aux 2 PI pour voir comment ils se comportent. Si les 2 boucles d'asserv semblent se comporter de manière à peu prêt similaire ( temps de réponse à un échelon de vitesse + tenu de la consigne en régime stabilisé ) et que le robot avance vaguement droit, c'est pas mal !

 >> Screenshot d'exemple de commande en vitesse + resultat <<


# Réglage des régulateur de cap et de distance

Les régulateurs en cap et distance sont de simples régulateurs proportionnels, ils sont donc facile à régler. Si le robot dérape au démarrage, ce n'est pas grave (le limiteur d'accélération règlera ça), mais il doit atteindre sa position sans oscillation. 

 >> screenshot avec commande en distance avec bon et mauvais réglage ( pas assez avec arret trop tôt + accoup et trop avec overshoot) <<


# Réglage des limiteurs d'accélération

Pour éviter de déraper on limite l'accélération à la sortie des 2 régulateurs (avant le mélange des consignes). La limite s'applique uniquement sur l'accélération, et pas sur la décélération! La décélération est géré directement par le régulateur proportionnel. 
Il est important que les consignes de vitesses limités en accélération soient atteignables !

La limite d'accélération en sortie du régulateur de cap est simple et est exprimé directement en mm/s^2 ( ou delta_max_par_tour_de_boucle/frequence_asserv ).
>> screenshot avec limitation en pente <<

La limite d'accélération en sortie du régulateur de distance est un poil plus complexe. On peut accélérer assez fort une fois le robot en mouvement, mais beaucoup moins quand il est à l'arrêt ou presque! Donc on va régler 3 valeurs : 
 * l'accélération minimale (acc_max) qui va être appliqué quand le robot est à l'arret
 * l'accélération maximale (acc_min) qui va être appliqué quand le robot avancera assez vite
 * la vitesse (V_seuil) à partir de laquelle on considèrera que le robot avance assez vite pour appliquer l'accélération maximale.

Si la vitesse courante est supérieure à V_seuil, alors l'accélération sera limité à acc_max
Sinon, l'accélération sera limité à  acc_min + |V_courante| / V_seuil * (acc_max-acc_min)


>> screenshot avec limitation pente << 