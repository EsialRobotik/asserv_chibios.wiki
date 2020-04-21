# Avant propos

Pour commencer à régler, il faut avoir un robot minimal. A savoir, vos moteurs avec la carte de puissance qui va bien, des roues codeuses et une source d'énergie ( de préférence la batterie que vous allez utiliser dans le robot).  Le tout doit être relié correctement et fonctionnel ( via l'interface Encoders on récupere des ticks si on bouge une roue codeuse, et une consigne via l'inteface MotorController doit faire bouger les moteurs ).
Par ailleurs, vous devez avoir une compréhension minimale du fonctionnement de l'asservissement en polaire d'un robot.

Si tout ce qui est mentionné dans le paragraphe précédent vous est inconnu..... Passez votre chemin :)

Ensuite, on commence par définir un sens pour le robot. Simplement, définir où est l'avant ( et donc à fortiori, où est à la droite et la gauche )


# Réglage du sens des encodeurs 

__Information dans plotjuggler__ : raw_encoder/left & raw_encodeur_right
Tout d'abord, régler les inversions dans votre classe encodeur pour que le codeur droit bouge dans plotjuggler lorsque vous faites tourner le codeur droit. Une fois fait, vérifiez que lorsque vous faites avancer le robot vers l'avant, les ticks des codeurs sont positifs. Exemple:
INSERT IMG !

# Réglage du sens des moteurs




