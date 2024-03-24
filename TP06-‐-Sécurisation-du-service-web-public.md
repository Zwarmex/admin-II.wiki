# Introduction

## Trois aspects sont à considérer dans la sécurisation du web

-   La sécurisation du serveur (hardening)
-   La sécurisation des données
-   La sécurisation des communications (HTTPS)

## A la fin de ce TP, vous devez être capable de

1. configurer de manière sécurisée un serveur web
1. mettre en place du HTTPS
1. sécuriser une base de données

## Infrastructure du TP5

![Image des containers docker](https://epheclln.github.io/admin-II/img/TP6-2.jpeg)

Notre fichier `docker-compose.yml` a été modifié pour être comme ceci :

```yaml
version: "1.0"
services:
    dns:
        build: ./bind
        container_name: dns
        restart: unless-stopped
        ports:
            - "53:53/tcp"
            - "53:53/udp"
        volumes:
            - "./bind/data/:/etc/bind/:rw"
        networks:
            dmz:
                ipv4_address: 10.0.0.2
    nginx:
        build: ./nginx
        container_name: web
        restart: unless-stopped
        ports:
            - "80:80"
            - "443:443"
        volumes:
            - ./nginx/html:/var/www/html
            - ./nginx/conf:/etc/nginx:ro
            - ./nginx/letsencrypt:/etc/letsencrypt
        networks:
            dmz:
                ipv4_address: 10.0.0.3
    mariadb:
        image: mariadb:latest
        container_name: db
        restart: unless-stopped
        env_file:
            - ./database/db.env
            - ./database/root.env
        volumes:
            - /home/samaze123/mysql:/var/lib/mysql
        networks:
            db_net:
                ipv4_address: 10.1.0.4
    php:
        build: ./php
        container_name: php
        restart: unless-stopped
        volumes:
            - "./nginx/html/www:/var/www/html/www"
        env_file:
            - ./database/db.env
        networks:
            dmz:
                ipv4_address: 10.0.0.5
            db_net:
                ipv4_address: 10.1.0.5

networks:
    dmz:
        name: dmz
        ipam:
            driver: default
            config:
                - subnet: 10.0.0.0/24
                  gateway: 10.0.0.1
    db_net:
        name: db_net
        ipam:
            driver: default
            config:
                - subnet: 10.1.0.0/24
                  gateway: 10.1.0.1
```

Seul **nginx** à des ports ouvert vers l'hôte.

Les fichiers **.env** possèdent les variables d'environnement utilisé a la connexion de la base de données et du PHP.

Le PHP contient les lignes de codes suivantes pour acceder a ces variables d'environnements :

```php
$dbname = getenv('MARIADB_DATABASE');
$dbhost = getenv('MARIADB_HOST');
$dbuser = getenv('MARIADB_USER');
$dbpass = getenv('MARIADB_PASSWORD');
```

## 2. Sécurisation serveur

Lors de l'installation du Docker Engine il a été ajouté aux paquets à mettre a jour avec un

```shell
sudo apt update && sudo apt upgrade
```

-   Il est donc toujours a jour car nous faisons souvent ces commandes et la mise en place d'un **cronjob** qui effectue régulièrement les mises à jour.
En utilisant la commande 
```shell
crontab -e
```
on peut modifier les cronjobs et leur fréquence d'éxecution.

Par exemple on a installé un cronjob qui effectue tous les jours à 5 heures du matin les mises a jour.

Il suffit d'écrire cette ligne lors de l'éxecution de la commande au dessus :
```shell
sudo apt update && sudo apt upgrade -y && sudo apt autoremove -y && sudo apt clean -y > /dev/null 2>&1
```
-   La plupart de nos images contiennent les images **latest** de sources vérifiées par Docker Hub.
-   Les seuls ports ouverts sont pour le DNS, le HTTP et le HTTPS.

# 3. Sécurisation des données

Afin de sécurisé nos données, nous allons mettre en pratique le principe d'utilisateur à moindre privilège.

## 3.1. Isolation de la base de données

Actuellement, nos trois containers sont regroupés dans un même subnet. Ce qui est vraiment une mauvaise pratique car un attaquant pour passer par le web afin de remonter vers notre base de données. Nous allons donc séparer notre réseau en deux subnets.

Créez, dans votre fichier docker-compose, deux réseaux Docker : dmz et db_net et connectez-y les containers de manière appropriée.
Vérifiez à l’aide de ping la connectivité entre le container nginxet le container php, celle entre le container phpet la db, ainsi que la non-connectivité entre le nginxet la DB.

![Our subnets](https://epheclln.github.io/admin-II/img/TP6-2.jpeg)

voici notre fichier docker-compose :

```dockerfile
version: '1.0'
services:
  dns:
    build: ./bind
    container_name: dns
    restart: unless-stopped
    ports:
      - "53:53/tcp"
      - "53:53/udp"
    volumes:
      - "./bind/data/:/etc/bind/:rw"
    networks:
      dmz:
        ipv4_address: 10.0.0.2
  nginx:
    build: ./nginx
    container_name: web
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/html:/var/www/html
      - ./nginx/conf:/etc/nginx:ro
      - ./nginx/letsencrypt:/etc/letsencrypt
    networks:
      dmz:
        ipv4_address: 10.0.0.3
  mariadb:
    image: mariadb:latest
    container_name: db
    restart: unless-stopped
    env_file:
      - ./database/db.env
      - ./database/root.env
    volumes:
      - /home/samaze123/mysql:/var/lib/mysql
    networks:
      db_net:
        ipv4_address: 10.1.0.4
  php:
    build: ./php
    container_name: php
    restart: unless-stopped
    volumes:
      - "./nginx/html/www:/var/www/html/www"
    env_file:
      - ./database/db.env
    networks:
      dmz:
        ipv4_address: 10.0.0.5
      db_net:
        ipv4_address: 10.1.0.5

networks:
  dmz:
    name: dmz
    ipam:
      driver: default
      config:
        - subnet: 10.0.0.0/24
          gateway: 10.0.0.1
  db_net:
    name: db_net
    ipam:
      driver: default
      config:
        - subnet: 10.1.0.0/24
          gateway: 10.1.0.1
```

On voit ici que le container PHP se trouve dans les deux subnets car c'est lui qui va faire la liaison entre notre serveur web et notre base de données.

## 3.2. Configuration d’un utilisateur non privilégié

Pour le moment le container PHP se connecte via l'utilisateur root à notre base de données, mais il n'a pas besoin d'autant de privilèges. Il n'a seulement besoin d'avoir l'accès en lecture (SELECT).

Pour définir dans le SGBDP MariaDB un nouvel utilisateur et limiter ses accès, on utilisera ces deux instructions dans le fichier woodytoys.sql;

```sql
CREATE USER 'wt-user'@'php' IDENTIFIED BY 'wt-pwd';
GRANT SELECT ON `woodytoys`.\* TO 'wt-user'@'php';
```

Attention : pour pouvoir utiliser le nom du container php, il faudra autoriser la résolution de noms dans la configuration mariadb, on va donc créer un fichier `my-resolve.cnf` où l'on va mettre ceci :

```conf
[mariadb]
disable-skip-name-resolve=1
```

/!\ N'oubliez pas de faire le bind mount comme montré dans le docker-compose plus haut, vous le monterez sur `/etc/mysql/conf.d/my-resolve.cnf`
Définissez les variables d’environnement `MARIADB_USER` et `MARIADB_PASSWORD` dans votre fichier db.env, puis modifiez le script PHP pour qu’il utilise ces valeurs au lieu de l’utilisateur et du mot de passe root. Nous avons ici utilisé des variables d’environnement pour transmettre les paramètres d’authentification. Néanmoins, ces derniers se retrouvent en clair dans les fichiers .env.

## 3.3. Backup de la DB

La prévention contre l’indisponibilité des données passe par la mise en place d’une solution de backup. Dans le cas de notre infrastructure Docker, on peut mettre deux choses en place :

Garantir la persistance des données en plaçant les fichiers de la DB dans un volume. Les données resteront donc stockées sur l’hôte même en cas de suppression du container.
Il est également possible d’exporter les données depuis le container vers un fichier sur l’hôte, à des fins de backup, tel que conseillé dans la documentation de l’image Docker MariaDB :

```
docker exec <container-name> mariadb-dump --all-databases -uroot -p"$MARIADB_ROOT_PASSWORD"' > /some/path/on/your/host/all-databases.sql
```

Ajoutez un volume pour le stockage des données MariaBD. Ces données se trouvent dans le répertoire /var/lib/mysql du container.

## 3.4. Logs de la DB

Afin de voir les logs vous pouvez faire cette commande :

```bash
docker logs -f <nom_container>
```

# 4. Sécurisation des communications avec HTTPS

Nous utiliserons l’autorité de certification Let’s Encrypt, via l’outil certbot, qui est disponible notamment sous forme de container.

## 4.1. HTTPS via un certificat auto-signé

### 4.1.1. Génération du certificat auto-signé avec OpenSSL

Dans un premier temps, nous allons générer un certificat que nous allons signer nous-mêmes grâce à notre clé privée. Cela permet de ne pas dépendre d’une autorité de certification, mais comme vous allez vous en rendre compte, les navigateurs ne considèrent pas (et à raison!) ce mécanisme comme sécurisé : en effet, n’importe qui peut auto-signer un certificat, ce qui implique que même si le chiffrement est en place, il n’y a aucune garantie sur l’authenticité du serveur.

Pour créer un certificat, trois étapes sont nécessaires :

-   Créer une paire de clés cryptographiques (format.key)
-   Générer une demande de certificat (format CSR - Certificate Signing Request)
-   Faire signer (ou auto-signer dans ce cas-ci) le certificat. Le résutlat sera au format CRT (Certificate )
    Les étapes 1 et 2 peuvent se réaliser en une fois avec la commande OpenSSLsuivante :

```bash
sudo openssl req -nodes -newkey rsa:4096 -keyout certificate/nginx-selfsigned.key -out certificate/nginx-selfsigned.csr
```

Il est possible de visualiser les clés et certificats produits :

```bash
sudo openssl rsa -noout -text -in certificate/nginx-selfsigned.key
sudo openssl req -noout -text -in certificate/nginx-selfsigned.csr
```

Pour auto-signer le certificat, on utilisera la commande suivante :

```
sudo openssl x509 -signkey certificate/nginx-selfsigned.key -in certificate/nginx-selfsigned.csr -req -days 365 -out certificate/nginx-selfsigned.crt
```

Et pour visualiser le certificat obtenu :

```
openssl x509 -noout -text -in certificate/nginx-selfsigned.crt
```

On peut constater qu’il est effectivement auto-signé, puisque le champ “Issuer” est identique au champ “subject”.

Sur votre VPS, générez avec OpenSSL un certificat auto-signé pour votre site web www.lx-y.ephec-ti.be.

### 4.1.2. Configuration de Nginx en HTTPS pour le virtualhost www

Trois éléments doivent être configurés pour permettre l’HTTPS pour le virtualhost www:

La redirection de tout le trafic du port 80 vers le port 443 :

```nginx
server {
listen 80;
server_name www.lx-y.ephec-ti.be.;
return 301 https://$host$request_uri;
}
```

On définit une seconde configuration pour le virtualhost, cette fois sur le port 443 :

```nginx
server {
listen 443 ssl;
server_name www.lx-y.ephec-ti.be.;
...
}
```

Dans cette configuration au niveau du port 443, on indique l’emplacement de la clé privée et du certificat :

```
ssl_certificate /etc/ssl/certs/nginx-selfsigned.crt;
ssl_certificate_key /etc/ssl/private/nginx-selfsigned.key;
```

## 4.2. Obtention automatique d’un certificat Let’s Encrypt pour le site www

La communication vers notre service web est à présent sécurisée, mais le certificat utilisé n’est pas considéré comme fiable par les navigateurs. Nous allons donc la certifié par une entité reconnue, dans notre cas, Let’s Encrypt.

Nous utiliserons l’outil certbot directement sur notre container nginx.

L’outil certbot va effectuer les étapes suivantes pour générer une demande de certificat et obtenir le certificat signé auprès de l’autorité de certification :

-   Générer les clés publique et privée
-   Générer la demande de certificat et l’envoyer au CA
    Récupérer une liste de challenges (voir : https://letsencrypt.org/docs/challenge-types/) contenant un token unique
-   Répondre à un de ces challenges afin de prouver la légitimité sur le certificat. Ce challenge consiste en général à publier le token fourni par l’autorité de certification sur une URL données du serveur web (challenge http-01, ou à insérer un record TXT contenant ce token dans la zone DNS (challenge dns-01.
-   Une fois le challenge rempli, récupérer le certificat signé et modifier la configuration nginxpour que ce dernier en tienne compte.
    Configurer votre site en HTTPS avec un certificat signé par Let’s Encrypt en effectuant les opérations suivante :

On va donc installer certbot sur notre container nginx (dans notre Dockerfile)

```bash
apt install certbot python3-certbot-nginx
```

Pour obtenir vos certificats : Lancez dans votre container la commande

```bash
certbot --nginx -d www.lx-y.ephec-ti.be.
```

Vous avez pu noter qu’un certificat a une date de péremption. Pour le renouveler, on peut utiliser la commande `certbot renew`.

Actuellement, nous avons créé nos certificats “à la main”.
Assurez-vous d’avoir le répertoire /etc/letsencrypt/ monté sur un volume (bind mount pour pouvoir examiner les fichiers produits), afin de rendre vos certificats persistants et de pouvoir y accéder en dehors du container nginx.

## 4.3. Obtention manuelle d’un certificat pour le domaine

Actuellement, nous avons vu comment obtenir un certificat pour un domaine spécifique, ou plusieurs domaines. Dans certains cas, il peut être intéressant d’obtenir un certificat pour l’ensemble d’un domaine (\*.lx-y.ephec-ti.be). On appelle un tel certificat un certificat wildcard.

Pour obtenir un tel certificat avec Let’s Encrypt, il faut utiliser le challenge DNS et non plus le challenge HTTP. En effet, il faut prouver qu’on a bien le contrôle sur le domaine.
Obtenez votre certificat wildcard en exécutant la commande suivante sur votre container nginx :

```bash
certbot certonly --manual --preferred-challenges=dns --email \<votre email\> --agree-tos -d \*.lx-y.ephec-ti.be.
```

Le programme certbots’interrompt après vous avoir donné le token à placer dans le record TXT spécifié (\_acme-challenge.lx-y.ephec-ti.be). Editez votre fichier de zone DNS pour le rendre disponible pour l’autorité de certification.

```dns
$TTL    86400
@               IN      SOA     ns.l1-3.ephec-ti.be. admin.l1-3.ephec-ti.be. (
                                2023041701      ; serial number
                                60              ; refresh
                                1800            ; retry
                                604800          ; expire
                                86400           ; minimum TTL
                                )
                IN      NS      ns.l1-3.ephec-ti.be.
                IN      A       54.37.15.74
ns              IN      A       54.37.15.74
www             IN      A       54.37.15.74
blog            IN      A       54.37.15.74
_acme-challenge IN      TXT     "ur_given_token"
```

Vérifiez la disponibilité du record TXT avec un dig. S’il vous permet d’obtenir le token, vous pouvez continuer l’exécution de certbot. Si le challenge réussit, ce dernier vous indiquera où se trouvent les certificat.
Changez votre configuration nginx pour que les certificats soient définis dans le contexte général et plus dans les contextes des Virtual Hosts. Adaptez les noms de fichiers des certificats pour que le certificat wildcard soit utilisé.
Vérifiez que le HTTPS fonctionne bien pour vos deux Virtual Hosts.

```nginx
events {
}

http {
    # Définition du nouveau format de log
    log_format log_per_virtualhost '[$host] $remote_addr [$time_local]  $status '
        '"$request" $body_bytes_sent';

    ssl_certificate /etc/letsencrypt/live/l1-3.ephec-ti.be/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/l1-3.ephec-ti.be/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
   
    server {
        server_name     www.l1-3.ephec-ti.be;
        index           index.html;
        root            /var/www/html/www;

        # Utilisation du nouveau format de log pour les logs d'accès
        access_log /dev/stdout log_per_virtualhost;

        location ~* \.php$ {
		fastcgi_pass 10.0.0.5:9000;
		include fastcgi_params;
		fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
	    }

    #    return 301 https://$host$request_uri;        
    listen 443 ssl; # managed by Certbot
    

    }    
  
    server {
        server_name     blog.l1-3.ephec-ti.be;
        index           index.html;
        root            /var/www/html/blog;

        # Utilisation du nouveau format de log pour les logs d'accès
        access_log /dev/stdout log_per_virtualhost;


    #    return 301 https://$host$request_uri;        
    listen 443 ssl; # managed by Certbot
    }

    server {
    if ($host = blog.l1-3.ephec-ti.be) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


        listen  80;
        server_name     blog.l1-3.ephec-ti.be;
    return 404; # managed by Certbot

    }

    server {
    if ($host = www.l1-3.ephec-ti.be) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


        listen  80;
        server_name     www.l1-3.ephec-ti.be;
    return 404; # managed by Certbot

}}
```

## 4.4. Révocation de certificat

Si vous souhaitez supprimer votre certificat, il vous suffit de lancer cette commande dans votre container nginx : 
```bash
certbot revoke --cert-name example.com --reason keycompromise
```