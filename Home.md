Welcome to the BriseGlace-V1.x wiki!

## Déploiement Linux

### Packages requis pour le serveur google speech
* sox (lib d'enregistrement audio : https://doc.ubuntu-fr.org/sox)

`npm install --save sox`

* grpc (https://github.com/grpc/grpc/blob/master/INSTALL.md)

`npm install grpc`

* node.js (https://doc.ubuntu-fr.org/nodejs)

`sudo apt-get update`

`sudo apt-get install nodejs npm`

### Credentials Google
* Générer depuis la gestion des credentials google console (https://console.developers.google.com/apis/credentials?project=avid-booth-186618)

* il y a un fichier dans le repo BriseGlace-DevToken.json
* l'ajouter à la racine du répertoire user 

* ajouter les lignes suivantes au fichier .profile

`nano ~/.profile`

`GOOGLE_APPLICATION_CREDENTIALS="/home/erasme/BriseGlace-DevToken.json"`

`export GOOGLE_APPLICATION_CREDENTIALS`

### Applications
* Installation chromium (https://doc.ubuntu-fr.org/chromium-browser)
* Installation de unclutter pour faire disparaitre le curseur souris (https://doc.ubuntu-fr.org/unclutter)
* Personnellement j'utilise atom pour éditer les scripts (https://doc.ubuntu-fr.org/atom)

### bidouille pour passer le login automatique (certains cas problèmatiques avec ubuntu 17.10)
https://askubuntu.com/questions/967847/ubuntu-17-10-gdm-auto-login-not-working

* éditer et décommenter les lignes /etc/gdm3/custom.conf

`# Uncoment the line below to force the login screen to use Xorg`

`WaylandEnable=false`


`# Enabling automatic login`

`AutomaticLoginEnable=true`

`AutomaticLogin=erasme`