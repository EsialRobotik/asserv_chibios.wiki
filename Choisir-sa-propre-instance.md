Comme expliqué plusieurs fois dans ces pages, le code a été pensé pour être instanciable facilement avec du hardware différent. 
Actuellement nous avons 2 instances assez proches pour nos robots et PM-robotix a sa propre instance. Je vais ici passer en revue ce qu'il va falloir faire comme choix pour avoir sa propre instance. Se référer à [l'architecture logiciel](https://github.com/EsialRobotik/asserv_nucleo/wiki/Architecture#architecture-logiciel) devrait vous aider.

# motorController

Il va falloir choisir et/ou créer une classe qui implémente cette interface qui permet d'appliquer une vitesse et un sens aux moteurs. Voir [MotorController](https://github.com/EsialRobotik/asserv_nucleo/wiki/Documentation-des-classes#motorcontroller-)


# Encoders

Il va falloir choisir et/ou créer une classe qui implémente cette interface qui permet de récupérer un nombre de tick encodeur depuis la dernière boucle d'asserv.

# PLL

C'est un estimateur de vitesse ( voir plus d'info [ICI](https://github.com/EsialRobotik/asserv_nucleo/wiki/Documentation-des-classes#pll-) ) qui permet d'avoir une bonne estimation de vitesse même avec peu de ticks encodeur. Si votre robot n'est pas très rapide, vous pouvez baisser la fréquence de la boucle d'asserv et vous passer de PLL.


# SpeedController

Vous devez choisir un contrôleur de vitesse, il en existe 2 : Un basique basé sur un PI et un étendu basé sur 3 PI choisi en fonction de la vitesse actuelle. Voir [ici](https://github.com/EsialRobotik/asserv_nucleo/wiki/Documentation-des-classes#speedcontroller) pour plus de détail.
La version basique sera amplement suffisante pour un robot assez lent.


# AccelerationDecelerationLimiter

Pour limiter l’accélération et éventuellement la décélération, il va falloir choisir des instances de l'interface AccelerationDecelerationLimiterInterface.  
Plusieurs choix s'offrent à vous, mais dans un 1er temps, contentez vous d'utiliser un SimpleAccelerationLimiter qui ne limite que l’accélération et sera facile à régler. 
 Voir [ici](https://github.com/EsialRobotik/asserv_nucleo/wiki/Documentation-des-classes#accelerationdecelerationlimiterinterface) pour plus de détail sur les instances existantes.


# Perdu ? 

Pour trouver de l'inspiration, regarder la page [des exemples d'instaciation](https://github.com/EsialRobotik/asserv_nucleo/wiki/Exemples-d'instanciation) peut aider, mais allez voir les main.cpp existant ( In code Veritas )



