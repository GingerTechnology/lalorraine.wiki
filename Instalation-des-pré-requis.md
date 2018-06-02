# Installer le gestionaire de "Package"

Afin d'automatiser un maximum le déploiement de modules ou l'ajout de librairies à notre projet nous avons besoin d'un "Package manager" pour windows ( à l'image de Brew ou Aptitude sur macOS / Debian ).

Pour cela nous allons utilisé "[Chocolatey](https://chocolatey.org/)"

1) Démarrer l'invité de commandes en mode administrateur.
* Taper "CMD" dans la barre de recherche d'application de windows
* Faire un clique droit sur "inviter de commande"
* Cliquer sur "Executer en tant qu'admin"

2) Lancer la commande suivante: 
@"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"

# Installer les packages nécéssaire à l'automatisation ainsi qu'au versioning sur GIT.

1) Installation de GIT: Permet de gérer le versionning de notre site sur gitHub.
* On retourne à la racine C/
* On tape la commande "choco install git"
* On confirme l'installation avec "Y" à la fin du download du package

2) Installation de NodeJS: Permet de lancer des script automatiser en Javascript, ainsi que d'utilisé la commande NPM
* Procédure similaire a GIT avec la commande: "choco install nodejs"

# On redemmare l'invité de commande (en mode Admin) pour acceder aux nouvelle commande des package précédent.

# On install le client vueJS pour deployer une application NUXT