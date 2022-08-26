# AccelerationDecelerationLimiterInterface

## AbstractAccelerationLimiter : 
classe abstraite utilisé par AdvancedAccelerationLimiter et SimpleAccelerationLimiter. Communalise le code qui permet d'appliquer une limite à l’accélération uniquement.

## SimpleAccelerationLimiter : 
La limite d’accélération est une constante 

## AdvancedAccelerationLimiter : 
J'ai observé avec plusieurs de nos robots, qu'on peut accélérer plus fort une fois le robot en mouvement qu'a l’arrêt. J'ai donc bricolé un petite algo pour faire varier l’accélération en fonction de la vitesse actuelle et donc accélérer plus fort une fois en mouvement tout en ne burnant pas au départ.
            Pour cela, on défini une accélération minimale (Acc_min) et une maximale (Acc_max) ainsi qu'une vitesse à partir de laquelle on considère qu'on peut appliquer l’accélération max (high_speed_threshold).
            Si la vitesse actuelle est nulle, on va utiliser Acc_min, si la vitesse actuelle est supérieure ou égale à high_speed_threshold, on va utiliser Acc_max, et entre 0 et high_speed_threshold, on va faire varier linéairement l’accélération max entre Acc_min et Acc_max.

## AccelerationDecelerationLimiter :
Permet de contrôler finement l’accélération et la décélération en marche avant et arrière. Cette classe est basée sur une version modifié de l'algo présentée ici : https://www.mdpi.com/1996-1073/12/7/1222/pdf
            L'algorithme tire parti du fait que le correcteur de distance est un proportionnel pur, et est donc prévisible. L'algorithme calcule d'abord une vitesse max atteignable avec une accélération/deceleration défini pour la consigne actuelle, puis en déduit une courbe qui va être soustraite à la sortie du régulateur P, de manière à générer une belle courbe qui permet de decellerer à la bonne vitesse, depuis le bon endroit, pour atteindre la cible. 
            Comme toujours dans ce genre de cas, cela ne fonctionne pas de manière magique, il faut régler un coeff d’amortissement (dampling) qui permet de décélérer plus tôt, car (entre autre) l'inertie du système n'est pas prise en compte dans le calcul.


# Encoder:

## MagEncoders: 
Demandez à Cho de PM-Robotix 
## ams_as5048b:
Demandez à Cho de PM-Robotix 
##QuadratureEncoder : 
Exploite les décodeur de quadrature hardware du microcontrôleur de la nucleo. On n'est donc pas pollué par des interruptions dans le flot d’exécution. 

# SpeedController:

## SpeedController :
Cette classe permet de contrôleur en vitesse une des roues du robot. La régulation est basé sur un PI avec une protection antiWindup, dont le principe a été repris de l'ODrive. 
## AdaptativeSpeedController :
Comme le speedController, cette classe régule en vitesse une des roues en utilisant un PI. A la différence prêt qu'il y a plusieurs set de (Kp;Ki) qui vont être utilisé en fonction de la vitesse actuelle de la roue. On s'est rendu compte qu'il est difficile de trouver un set de (Kp;Ki) qui permette à la fois de suivre des consignes de vitesse faibles et fortes ( sans un overshoot de taré hein :-D ). Actuellement j'ai 3 set de (Kp;Ki) possible dans la classe, mais en utilisation je me suis rendu compte que 2 suffisent en général.
Cette classe est un enfant de SpeedController, ce qui permet de la substituer et de ne pas dupliquer le code du PI. Mais le résultat n'est vraiment pas fou en terme d'ingénierie logiciel, donc je pense faire une vrai interface SpeedController.

# motorController : 
## motorController :
Interface qui permet d'ajouter d'autres carte moteur...
## MD22 :
Carte de puissance (https://www.robot-electronics.co.uk/htm/md22tech.htm) qui date de temps imémoriaux (d'avant notre vénérable président, c'est dire !). Qui est grosse, pas pratique, ne peut pas fournir beaucoup de courant, mais à l'avantage d'être quasi idiot-proof :)
##Vnh5019: 
Demandez à Cho de PM-Robotix 
