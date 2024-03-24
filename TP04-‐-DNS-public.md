# Introduction

## A la fin de ce TP, vous devez être capable de

-   Définir un fichier de zone pour les services publics de l’entreprise WoodyToys
-   Configurer un serveur de nom qui fera autorité sur cette zone
-   Sécuriser la zone en mettant en place le DNSSEC.

## Création du service DNS

Dans un fichier `docker-compose.yml`, renseigner les attribut du service DNS grâce a une image déja créée par d'autres.

Voici notre `docker-compose.yml` :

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

Il faut déja savoir que le nom `docker-compose.yml` commence à devenir obsolète et devient petit à petit `compose.yml` et que la version du yml est aussi petit à petit retirée (ici : `version: '1.0'`).
