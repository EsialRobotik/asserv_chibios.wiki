# Architecture hardware

![](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/EsialRobotik/asserv_nucleo/master/misc/hw_instane.plantuml)
[Voir l'image en grand](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/EsialRobotik/asserv_nucleo/master/misc/hw_instane.plantuml)

TODO: ajouter photo

Ceci est une présentation de **notre** instanciation matériel du code de l'asserv. Il est possible et déjà prévu de faire une autre instance pour utiliser des encodeurs différents et une carte de puissance moteur différente. Pour cela, vous devrez faire votre propre instance en implémentant votre propre main.cpp qui devrait se trouver dans :  
``` bash
src/Robots/MonRobot/main.cpp 
```

Puis, il faudra spécifier au main votre main.cpp personnel via:
``` shell
make ROBOT=MonRobot
```


# Architecture logiciel 

![](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/EsialRobotik/asserv_nucleo/master/misc/arch.plantuml)
[Voir l'image en grand](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/EsialRobotik/asserv_nucleo/master/misc/arch.plantuml)


# Architecture asservissement
![](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/EsialRobotik/asserv_nucleo/master/misc/bloc_asserv.plantuml)
[Voir l'image en grand](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/EsialRobotik/asserv_nucleo/master/misc/bloc_asserv.plantuml)