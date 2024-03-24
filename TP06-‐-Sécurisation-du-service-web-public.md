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
