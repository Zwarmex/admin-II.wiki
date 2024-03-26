# Introduction

## A la fin de ce TP, vous devez être capable de

-   Définir un fichier de zone pour les services publics de l’entreprise WoodyToys
-   Configurer un serveur de nom qui fera autorité sur cette zone
-   Sécuriser la zone en mettant en place le DNSSEC.

## Création du service DNS

Dans un fichier `docker-compose.yml`, renseigner les attribut du service DNS grâce a une image déja créée par d'autres.

### Voici notre `docker-compose.yml`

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
            admin-II:
                ipv4_address: 10.0.0.2
networks:
    admin-II:
        name: admin-II
        ipam:
            driver: default
            config:
                - subnet: 10.0.0.0/24
                  gateway: 10.0.0.1
```

**_Il faut déja savoir que le nom `docker-compose.yml` commence à devenir obsolète et devient petit à petit `compose.yml` et que la version du yml est aussi petit à petit retirée (ici : `version: '1.0'`)._**

Comme indiqué dans le `docker-compose.yml`, l'image n'est pas expressément écrite mais dans un `Dockerfile` situé dans le dossier `bind`.

### `Dockerfile`

```Dockerfile
FROM ubuntu/bind9:latest

EXPOSE 53/udp
EXPOSE 53/tcp

RUN apt-get update && \
    apt-get install -y dnsutils && \
    apt-get autoremove -y && \
    apt-get clean -y && \
    rm -rf /var/lib/apt/lists/*
RUN cd /etc/bind/ && \
    dnssec-keygen -a RSASHA256 -b 2048 -n ZONE l1-3.ephec-ti.be && \
    dnssec-keygen -f KSK -a RSASHA256 -b 4096 -n ZONE l1-3.ephec-ti.be
```

La première ligne est pour importer l'image _bind_, les deux autres pour ouvrir le _port 53 en TCP et UDP_, mettre a jour le container et de retirer tous les paquets qui serait obsoletes et eviter ainsi du gaspillage de disque et la dernière pour signer la zone avec `DNSSEC`.

### `Named.conf`

Comme indiqué dans le `docker-compose.yml`, on a ajouté un volume :

```yaml
volumes:
    - "./bind/data/:/etc/bind/:rw"
```

Dans ce volume il y a un fichier nommé `named.conf` avec ces instructions :

```named.conf
options {
 directory "/var/cache/bind";
 // version statement for security to avoid hacking known weaknesses
 // if the real version number is revealed
 version "not currently available";
 allow-query { any; };
 allow-query-cache { none; };
 recursion no;
};

zone "l1-3.ephec-ti.be." {
 type master;
 file "/etc/bind/l1-3.ephec-ti.be.zone";
 allow-transfer {
  none;
 };
 inline-signing yes;
 dnssec-policy default;
};
```

### `Resources Record`

Les RR envoyés à la zone parent sont :

```zone.conf
l1-3    IN    NS    ns.l1-3.ephec-ti.be.
ns.l1-3 IN    A     54.37.15.74
```

### `l1-3.ephec-ti.be.zone`

Le fichier de zone `l1-3.ephec-ti.be.zone` contient les informations suivantes :

```zone.conf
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
```

On peut vérifier la zone gérée grâce a cette commande :

```shell
delv www.l1-3.ephec-ti.be
```

Et la réponse à cette commande est :

```shell
;; validating www.l1-3.ephec-ti.be/A: no valid signature found
; unsigned answer
www.l1-3.ephec-ti.be.   72195   IN      A       54.37.15.74
www.l1-3.ephec-ti.be.   3200171710 IN   RRSIG   A 13 4 86400 20240331203033 20240324175324 27205 l1-3.ephec-ti.be. US5sUZKCqFblBVS4QdZK1ivjsFQMQtdArpTsfNYNBiTZRUoViQDBWwNm nloJ5b44zlXMW4vAvYv3btysKAAAyg==
```

Un fois tout celà fait, il est nécessaire de transmettre notre DS à la zone parent. Pour ce faire, il vous suffit de vous rendre à l'endroit où se trouve vos clés (généralement dans /etc/bind ou /var/cache/bind) et de faire cette commande ```dnssec-dsfromkey -f K<key-id>+<key-tag>.key <votre-zone>``` et voici un exemple de ce que vous devriez recevoir : 
```bash
l1-3.ephec-ti.be. IN DS 15246 13 2 C43B94A2920B06BA7C3A01DB95D8EBBE7800B647021BA7EB6F387EE0734CD955
```
