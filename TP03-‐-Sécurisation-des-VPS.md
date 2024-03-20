# Introduction
## A la fin de ce TP, vous devez être capable de :

1. mettre en oeuvre l’authentification SSH par clés
2. sécuriser les utilisateurs Linux (sudo, root)
3. comprendre l’utilisation d’un parefeu iptables
4. mettre en place le système de prévention d’intrusion Fail2Ban
5. définir un fichier docker-compose décrivant une infrastructure de containers et ses paramètres.


## Voici un récapitulatif des étapes à réaliser dans ce tutoriel, avec quelques remarques complémentaires :
* Avant toute chose, une fois que vous vous êtes connectés ```ssh debian@{ipv4_vps}```, vous devez absolument changer votre mot de passe ```passwd```!
* Mettre à jour le système d’exploitation
  ```sudo apt update && sudo apt upgrade```
* Modifier le port d’écoute SSH par défaut. Cela vous amènera à modifier la configuration du serveur SSH : vous verrez que cela est similaire à ce que vous avez fait au premier semestre dans les TPs Admin I.
  * Vous devez vous rendre dans le fichier ```/etc/ssh/sshd_config```.
  * Vous devez aller décommenter la ligne ```Port 22``` tout en changeant aussi le numéro de port.
  * A présent vous devrez rentrer la commande ```ssh debian@{ipv4_vps} -p{port_défini}``` afin de vous connecter au VPS
* Créer un utilisateur avec des droits restreints : vous travaillerez au quotidien de préférence à partir de cet utilisateur (principe du moindre privilège). ```useradd {nom}``` Puis changer le mot de passe de ce user ```passwd {nom}```.**Notes** :
  * Ajoutez ce nouvel utilisateur au groupe “docker” pour vous faciliter la vie par la suite.
    * ```usermod -G groupa,groupb user-name```
  * Vérifiez bien que ce nouvel utilisateur peut se connecter en SSH avant d’effectuer l’étape suivante!
* Désactiver l’accès SSH de l’utilisateur ```root```
  * Ajouter cette ligne ```PermitRootLogin no``` dans le fichier ```/etc/ssh/sshd_config```.
* Configurer le pare-feu : dans un premier temps, contentez-vous de laisser passer le traffic vers votre port SSH et vers les ports DNS. Nous rajouterons d’autres ports par après. **Note** : Le tutoriel OVH propose d’utiliser ```iptables```, mais n’hésitez pas à lui préférez ```ufw```, qui est nettement plus facile d’utilisation.
  * Utilisez ```nmap``` pour vérifier que votre pare-feu fonctionne et qu’il n’y a pas de ports non nécessaires encore accessibles.
  * ```netstat``` peut également vous être utile pour identifier des services qui tournent de manière superflues : une fois identifiés, si vous êtes sûr qu’ils sont inutiles, vous pouvez les éteindre.
* Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH. Vous rajouterez ultérieurement d’autres services au fur et à mesure de leur mise en place.

## Initialisation connection ssh par clé.

* Il faut d'abord clé votre jeu de clés privée/publique.
  ```
  root@bck2:/etc# ssh-keygen
  Generating public/private rsa key pair.
  Enter file in which to save the key (/root/.ssh/id_rsa):
  Enter passphrase (empty for no passphrase):
  Enter same passphrase again:
  Your identification has been saved in /root/.ssh/id_rsa.
  Your public key has been saved in /root/.ssh/id_rsa.pub.
  The key fingerprint is:
  SHA256:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx root@bck2.example.com
  The key's randomart image is:
  +---[RSA 2048]----+
  |.  oo*%=+o..     |
  |.++.oX+=. .      |
  |..+ooo=. .       |
  |   E.+. .o.      |
  |    +   S..+     |
  |     . +. =      |
  |      o  = o     |
  |      .o+ +      |
  |       +o.       |
  +----[SHA256]-----+
  ```
* Il faut ensuite rajouter votre clé publique dans le fichier ```/.ssh/known_hosts```.
* Vous devez aussi ajouter votre clé privé dans vos agents ssh sur votre machine ```ssh-add /path/to/id_rsa```.
Sur le VPS, vous devez allez modifier le fichier ```/etc/ssh/sshd_config``` afin de n'autoriser que la connection via la clé ssh et non plus par mot de passe. ```PasswordAuthentication no```