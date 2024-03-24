# Introduction
## A la fin de ce TP, vous devez être capable de :

* configurer un ou plusieurs sites web sur un serveur (rappel du premier semestre),
* mettre en place une base de données pour un site web dynamique

# Table of content
[5.1.1 Mise en place d'un site web statique](#511-Mise-en-place-d'un-site-web-statique)

[5.1.2 Virtual Hosting](#512-Virtual-Hosting)

[5.1.3 Logging](#513-Logging)

***

#5.1 Configuration de base d'un serveur web
## 5.1.1 Mise en place d'un site web statique
On va donc devoir lancer un container nginx ainsi que le fichier ```/etc/nginx/nginx.conf```.
On va créer tout ça dans un bind mount afin de pouvoir modifier les fichiers localement. 
Nous avons décider de directement travailler dans un fichier docker-compose dont voici le code :

```dockerfile
# docker-compose.yaml

version: '1.0'
services:
  dns:
    build: ./bind
    container_name: dns
    restart: always
    ports:
      - "53:53/tcp"
      - "53:53/udp"
    volumes:
      - "./bind/data/:/etc/bind/:rw"
    networks:
      dmz:
        ipv4_address: 10.0.0.2
  nginx:
    image: nginx:latest
    container_name: web
    restart: always
    ports:
      - "80:80"
    volumes:
      - ./nginx/html:/var/www/html
      - ./nginx/conf:/etc/nginx
    networks:
      dmz:
        ipv4_address: 10.0.0.3
networks:
  dmz:
    name: dmz
    ipam:
      driver: default
      config:
        - subnet: 10.0.0.0/24
          gateway: 10.0.0.1
```
On peut voir que nous avons directement créé un réseau Docker afin de pouvoir lui attribuer l'adresse ip que nous souhaitions.
Vous devez donc aussi créer un fichier de configuration ```/etc/nginx/nginx.conf``` où vous placerez ce code :
```nginx
events {
}
http {
	server {
	    listen          80;
	    server_name     www.lx-y.ephec-ti.be;
	    index           index.html;
	    root            /var/www/html/www/;
	}
}

```
Vous devrez donc aussi faire en sorte d'avoir un fichier html dans l'emplacement donné dans le volume du docker-compose.

## 5.1.2 Virtual Hosting
Afin d'avoir un deuxième site web, nous avons deux possibilités :
  - Reverse Proxy
  - Virtual Hosting

Dans le cadre de ce tp, nous avons dû travailler à l'aide du virtual hosting.
Pour ce faire, nous devons : 
  * modifier le fichier ```/etc/nginx/nginx.conf```

Pour ce faire il suffit de rajouter un autre serveur dans le fichier : 

```nginx

events {
}

http {

   
    server {
        listen 80
        server_name     www.l1-3.ephec-ti.be;
        index           index.html;
        root            /var/www/html/www;
 }
    server {
        listen 80
        server_name     blog.l1-3.ephec-ti.be;
        index           index.html;
        root            /var/www/html/blog;
}}

```
ainsi qu'un dossier site-available avec dedans, 2 fichiers, un pour chaque site.

  * rajouter un record dans notre fichier de zone dns
```dns
blog           IN      A       {adresse ip host}
```

Il ne suffit plus que de relancer le container.

## 5.1.3 Logging

Les logs des serveurs web nginx se trouvent sous ```/var/log/nginx```. En y regardant de plus près, on voit, qu'effectivement il y a bien les logs. Cependant on ne sait pas voir de quel virtual host elles proviennent. Pour cela, nous allons définir un nouveau format de logs directement dans le fichier ```/etc/nginx/nginx.conf``` en y rajoutant dans le contexte global :
```nginx
log_format log_per_virtualhost '[$host] $remote_addr [$time_local]  $status '
    '"$request" $body_bytes_sent';
```
On doit la ligne ```access_log /dev/stdout log_per_virtualhost;``` dans chaque server.

Avec tout ceci vous devriez voir les logs et vous devriez aussi voir la provenance de celles-ci. Vous pouvez le vérifier en faisant la commande ```docker logs -f web```


## [5.2 Serveur web dynamique](https://github.com/Zwarmex/admin-II/wiki/5.2-Serveur-web-dynamique)
