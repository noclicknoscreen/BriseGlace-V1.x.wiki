### Procédure d'installation git

https://help.github.com/articles/set-up-git/

https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/

### Installation des packages Ubuntu requis pour le serveur

* Penser à update la liste des serveurs avant installation : `sudo apt-get update`

Package requis :

* node.js (https://doc.ubuntu-fr.org/nodejs)
* npm
* Chromium (https://doc.ubuntu-fr.org/chromium-browser)
* Unclutter, pour faire disparaitre le curseur souris (https://doc.ubuntu-fr.org/unclutter)
* Git
* ssh (si non installé ou pas à jour)

`sudo apt-get install nodejs npm chromium-browser unclutter git ssh sox`

### Packages Node requis pour le serveur google speech
* sox (lib d'enregistrement audio : https://doc.ubuntu-fr.org/sox)

`npm install --save sox`


* grpc (https://github.com/grpc/grpc/blob/master/INSTALL.md)

`npm install grpc`

### Credentials Google
* Générer depuis la gestion des credentials google console (https://console.developers.google.com/apis/credentials?project=avid-booth-186618)

* il y a un fichier dans le repo BriseGlace-DevToken.json
* l'ajouter à la racine du répertoire user 

* ajouter les lignes suivantes au fichier .profile

`nano ~/.profile`

`GOOGLE_APPLICATION_CREDENTIALS="/home/erasme/BriseGlace-DevToken.json"`

`export GOOGLE_APPLICATION_CREDENTIALS`

### Applications
* Personnellement j'utilise atom pour éditer les scripts (https://doc.ubuntu-fr.org/atom)

### bidouille pour passer le login automatique (certains cas problèmatiques avec ubuntu 17.10)
https://askubuntu.com/questions/967847/ubuntu-17-10-gdm-auto-login-not-working

* éditer et décommenter les lignes /etc/gdm3/custom.conf

`# Uncoment the line below to force the login screen to use Xorg`

`WaylandEnable=false`


`# Enabling automatic login`

`AutomaticLoginEnable=true`

`AutomaticLogin=erasme`

### Problème avec le login-automatique et le keyring

Par sécurité, ubuntu demande un mot de passe pour certaines application lorsque le login est automatique. Pour régler le problème, lancez l'application "Passwords and Keys", faites un clique-droit sur le keyring "login", et changez le password pour mettre un password vide.

### Penser à enlever le mode veille !
sudo nano /etc/lightdm/lightdm.conf

Edit [Seat Defaults] part: 

xserver-command=X -s 0 dpms
