# Installer Ubuntu dans Windows sans une VM qui ne fonctionne qu'à moitié

C'est très simple : WSL et XLaunch sont vont meilleurs amis !! Vous pouvez suivre cette excellent tuto de Korben pas à pas : https://korben.info/linux-wsl-gui-interface-graphique-windows-10.html

Vous allez donc installer les éléments suivants :

* WSL qui va vous permettre d'intégrer Ubuntu de façon quasi transparente dans votre Windows 10
* Ubuntu **18.04 LTS** pour pouvoir compiler et utiliser PlotJuggler
* XServer pour ouvrir les interfaces Linux dans Windows
* Toutes les dépendances des projets asserv_nucleo et PlotJuggler

Il faut également lancer les commandes ci-dessous pour ajouter 2-3 trucs et modifier des permissions
`sudo apt-get install gcc g++`
`sudo apt-get -y install cmake`
`sudo adduser $(whoami) dialout`
`sudo chmod 666 /dev/ttyS3`
`sudo chmod 666 /dev/ttyS4`
`sudo apt-get install libtool`
`sudo apt-get install libusb-1.0`

Et créer le fichier suivant

`sudo vim /etc/wsl.conf`
`[automount]
options = "metadata"
enabled = true`

# Travailler sous windows

Pour coder et compiler : 

* L'IDE qui va bien : https://code.visualstudio.com/
* Le plugin qui va bien : https://code.visualstudio.com/docs/remote/wsl
* Il suffit ensuite de lancer Visual Studio Code et de démarrer le plugin WSL dans le répertoire **/mnt/c/path_vers_votre_code**
* Vous pouvez utiliser Make directement depuis le terminal intégré dans VSCode

Lancer PlotJuggler

* Dans le répertoire de PlotJuggler, après installation, lancer : `sudo PlotJuggler -t`
* Pour savoir quel port utiliser, allez dans le gestionnaire de périphérique Windows > Port COM et LPT > Repérer le port série (en général COM4). S'il s'agit de COM4, il faudra utiliser /dev/ttyS4