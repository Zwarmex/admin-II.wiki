# Introduction
## A la fin de ce TP, vous devez être capable de :

* configurer un ou plusieurs sites web sur un serveur (rappel du premier semestre),
* mettre en place une base de données pour un site web dynamique

# Table of content
[5.1 Configuration de base d'un serveur web](#51-Configuration-de-base-d'un-serveur-web)
  
  - [5.1.1 Mise en place d'un site web statique](#511-Mise-en-place-d'un-site-web-statique)

  - [5.1.2 Virtual Hosting](#512-Virtual-Hosting)

  - [5.1.3 Logging](#513-Logging)

[5.2 Serveur web dynamique](#52-Serveur-web-dynamique)

  - [5.2.1 Installation de la DB](#521-installation-de-la-db)

  - [5.2.2 Premier script PHP](#522-premier-script-php)

  - [5.2.3 Connexion entre l’application web et la base de données](#523-Connexion-entre-l’application-web-et-la-base-de-données)
***

# 5.1 Configuration de base d'un serveur web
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

# 5.2 Serveur web dynamique
## 5.2.1 Installation de la DB
On va d'abord initialiser la base de donnée via notre docker-compose en rajoutant : 
```dockerfile
  mariadb:
    image: mariadb:latest
    container_name: db
    restart: always
    environment: 
      - MYSQL_ROOT_PASSWORD="mypass"
    volumes:
      - /home/samaze123/mysql:/var/lib/mysql
    networks:
      admin_II:
        ipv4_address: 10.0.0.4
```
Une fois le docker compose lancé, nous allons installé le logiciel permettant d'interagir avec la base de donnée sur notre vps ```sudo apt install mariadb-client```. Et nous allons lancer la commande ```mysql -h <IP du container mariaDB> -u root -pmypass```

Afin de continuer le tp nous allons remplir notre base de données. Dans le bind mount, nous allons créer un fichier woodytoys.sql avec ces commandes : 
```mysql
USE woodytoys;

CREATE TABLE products (id mediumint(8) unsigned NOT NULL auto_increment,product_name varchar(255) default NULL,product_price varchar(255) default NULL,PRIMARY KEY (id)) AUTO_INCREMENT=1;

INSERT INTO products (product_name,product_price) VALUES ("Set de 100 cubes multicolores","50"),("Yoyo","10"),("Circuit de billes","75"),("Arc à flèches","20"),("Maison de poupées","150");

```

Nous allons ensuite exécuter cette commande ```mysql -h <IP du container MariaDB> -u root -pmypass < woodytoys.sql```Et nous allons vérifier depuis le client sur le vps : 
```mysql
MariaDB [(none)]> use woodytoys;
[...]
MariaDB [woodytoys]> show tables;
[...]
MariaDB [woodytoys]> select * from products
[...]

```

## 5.2.2 Premier script PHP

Nous allons à présent reprendre notre serveur nginx, et lui ajouter la possibilité d’exécuter un script PHP permettant la récupération et l’affichage des données de notre catalogue.

Créez un nouveau sous-répertoire pour les fichiers du container php. Ajoutez-y un nouveau fichier Dockerfile avec le contenu ci-dessous :
```php
FROM php:8.3-fpm 
RUN docker-php-ext-install mysqli
```
et toujours dans l'optique du docker-compose on va rajouter ceci : 
```dockerfile
php:
    build: ./php
    container_name: php
    restart: always
    volumes:
      - "./nginx/html/www:/var/www/html/www"
    networks:
      admin-II:
        ipv4_address: 10.0.0.5

```

Dans votre répertoire contenant les fichiers HTML du virtualhost site1, ajoutez products.phpcontenant le code PHP suivant : ```<?php phpinfo(); ?>```. Ce code générera simplement une page reprenant la version de PHP utilisée. Ce répertoire sera partagé entre le container nginxet le container php, afin qu’ils aient tout deux accès au script php.
.
Modifiez le virtual host wwwdans la configuration nginx comme indiqué ci-dessous. Notez la directive location: elle précise ce que doit faire nginxavec les fichiers terminant par l’extension .php, à savoir le transmettre via le protocole FastCGI au container php-fpm, qui écoute sur le port 9000. Adaptez l’adresse IP de la directive fastcgi_passpour que cela corresponde à votre situation.
```nginx
server {
	listen 80;
	server_name www.l1-3.ephec-ti.be;
	index index.html;
	root /var/www/html/www/;
	location ~* \.php$ {
		fastcgi_pass [IP du container PHP]:9000;
		include fastcgi_params;
		fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
	}
}
```

Si tout va bien, en accédant à la page site1.lx-y.ephec-ti.be/products.php, vous devriez voir une page listant votre configuration PHP. Si cela ne fonctionne pas : utilisez docker logscomme point de départ de votre troubleshooting.

A cette étape nous avons rencontré un problème, et enfaite nous avons remarque qu'il manquait un fichier fastcgi_params dans le dossier où se trouve le fichier nginx.conf. Nous l'avons donc créé et nous l'avons remplis avec : 
```
fastcgi_param  QUERY_STRING       $query_string;
fastcgi_param  REQUEST_METHOD     $request_method;
fastcgi_param  CONTENT_TYPE       $content_type;
fastcgi_param  CONTENT_LENGTH     $content_length;

fastcgi_param  SCRIPT_FILENAME    $document_root$fastcgi_script_name;
fastcgi_param  SCRIPT_NAME        $fastcgi_script_name;
fastcgi_param  REQUEST_URI        $request_uri;
fastcgi_param  DOCUMENT_URI       $document_uri;
fastcgi_param  DOCUMENT_ROOT      $document_root;
fastcgi_param  SERVER_PROTOCOL    $server_protocol;
fastcgi_param  REQUEST_SCHEME     $scheme;
fastcgi_param  HTTPS              $https if_not_empty;

fastcgi_param  GATEWAY_INTERFACE  CGI/1.1;
fastcgi_param  SERVER_SOFTWARE    nginx/$nginx_version;

fastcgi_param  REMOTE_ADDR        $remote_addr;
fastcgi_param  REMOTE_PORT        $remote_port;
fastcgi_param  SERVER_ADDR        $server_addr;
fastcgi_param  SERVER_PORT        $server_port;
fastcgi_param  SERVER_NAME        $server_name;

# PHP only, required if PHP was built with --enable-force-cgi-redirect
fastcgi_param  REDIRECT_STATUS    200;
```

Nous avons ensuite tout relancer et tout était correct.

## 5.2.3 Connexion entre l’application web et la base de données

On va donc maintenant créer un fichier ```product.php``` afin de pouvoir lier la base de donnée avec notre site web.
```html
<html>
<style>
      table,
      th,
      td {
        padding: 10px;
        border: 1px solid black;
        border-collapse: collapse;
      }
</style>

<head>
<title>Catalogue WoodyToys</title>
</head>

<body>
<h1>Catalogue WoodyToys</h1>

<?php
$dbname = 'woodytoys';
$dbuser = 'root';
$dbpass = 'mypass';
$dbhost = '172.17.0.5';
$connect = mysqli_connect($dbhost, $dbuser, $dbpass) or die("Unable to connect to '$dbhost'");
mysqli_select_db($connect,$dbname) or die("Could not open the database '$dbname'");
$result = mysqli_query($connect,"SELECT id, product_name, product_price FROM products");
?>

<table>
<tr>
    <th>Numéro de produit</th>
    <th>Descriptif</th> 
    <th>Prix</th>
</tr>

<?
while ($row = mysqli_fetch_array($result)) {
    printf("<tr><th>%s</th> <th>%s</th> <th>%s</th></tr>", $row[0], $row[1],$row[2]);
}
?>

</table>
</body>
</html>

```

