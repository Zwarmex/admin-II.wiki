A la fin de ce TP, vous devez être capable de :

-   Comprendre les paramètres principaux de la configuration du service mail
-   Expliquez et mettre en oeuvre du chiffrement dans les mails
-   Expliquez et mettre en oeuvre l’authentification du service mail (Reverse DNS, SPF, DKIM et DMARC)
-   Expliquez et mettre en oeuvre du filtrage de spam

# 7.1 Introduction et mise en place du service mail

Dans le cadre de ce tp nous allons utilisé l'image docker `docker-mail-server`.

## 7.1.1 Configuration au niveau du DNS

Pour ce faire nous allons devoir ajouter un RR de type MX pour indiquer le nom de notre serveur mail. Voici notre fichier de zone suite au modification nécessaire :

```dns
$TTL    86400
@               IN      SOA     ns.l1-3.ephec-ti.be. admin.l1-3.ephec-ti.be. (
                                2023041701      ; serial number
                                14400              ; refresh
                                3600            ; retry
                                604800          ; expire
                                86400           ; minimum TTL
                                )
                IN      NS      ns.l1-3.ephec-ti.be.
                IN      A       54.37.15.74
                IN      MX  10  mail.l1-3.ephec-ti.be.
ns              IN      A       54.37.15.74
www             IN      A       54.37.15.74
blog            IN      A       54.37.15.74
_acme-challenge IN      TXT     "mY337FXz0PILDYw762WT4fiYK3Cx4HgPfIMcpO2omX8"
mail            IN      A       54.35.15.74
```

Il faut ensuite envoyer le RR PTR à notre fournisseur du VPS, dans notre cas à notre professeur. Voici notre PTR `mail.l1-3.ephec-ti.be IN PTR 54.37.15.74`.

## 7.1.2 Récupération des fichiers pour le serveur mail

On va donc créer un dossier pour notre serveur mail. Nous allons nous rendre dedans et effectuer ces commandes :

```bash
DMS_GITHUB_URL="https://raw.githubusercontent.com/docker-mailserver/docker-mailserver/master"
wget "${DMS_GITHUB_URL}/compose.yaml"
wget "${DMS_GITHUB_URL}/mailserver.env"
```

On peut voir que ici est utilisé un fichier `compose.yaml`, cependant nous préférons continuer à utiliser notre fichier docker-compose dont voici l'apparence :

```docker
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
  mailserver:
    image: ghcr.io/docker-mailserver/docker-mailserver:latest
    container_name: mail
    # Provide the FQDN of your mail server here (Your DNS MX record should point to this value)
    hostname: mail.l1-3.ephec-ti.be
    env_file: ./mail/mailserver.env
    # More information about the mail-server ports:
    # https://docker-mailserver.github.io/docker-mailserver/latest/config/security/understanding-the-ports/
    # To avoid conflicts with yaml base-60 float, DO NOT remove the quotation marks.
    ports:
      - "25:25"    # SMTP  (explicit TLS => STARTTLS, Authentication is DISABLED => use port 465/587 instead)
      - "143:143"  # IMAP4 (explicit TLS => STARTTLS)
      - "465:465"  # ESMTP (implicit TLS)
      - "587:587"  # ESMTP (explicit TLS => STARTTLS)
      - "993:993"  # IMAP4 (implicit TLS)
    volumes:
      - ./mail/data/dms/mail-data/:/var/mail/
      - ./mail/data/dms/mail-state/:/var/mail-state/
      - ./mail/data/dms/mail-logs/:/var/log/mail/
      - ./mail/data/dms/config/:/tmp/docker-mailserver/:ro
      - /etc/localtime:/etc/localtime:ro
      - ./nginx/letsencrypt:/etc/letsencrypt
    restart: unless-stopped
    stop_grace_period: 1m
    # Uncomment if using `ENABLE_FAIL2BAN=1`:
    # cap_add:
    #   - NET_ADMIN
    healthcheck:
      test: "ss --listening --tcp | grep -P 'LISTEN.+:smtp' || exit 1"
      timeout: 3s
      retries: 0
    networks:
      dmz:
        ipv4_address: 10.0.0.6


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

Nous avons simplement recopier le contenu du fichier compose.yaml dans notre docker-compose en modifiant le FQDN.
Nous allons aussi modifier le fichier `mailserver.env` afin de mettre la valeur letsencrypt à la variable SSL_TYPE.

## 7.1.3 Certificat TLS

Pour ce faire nous allons simplement rajouter un bind mount dans notre docker-compose afin de partager nos certificat avec notre serveur mail.

## 7.1.4 Démarrage et test du serveur

Nous allons à présent pouvoir démarrer notre serveur mail, mais avant celà nous allons créer un fichier setup.sh qui va nous permettre de créer nos différents utilisateurs.

```bash
docker exec -ti mail setup email add samaze123@l1-3.ephec-ti.be
docker exec -ti mail setup email add zwarmex@l1-3.ephec-ti.be

docker exec -ti mail setup alias add postmaster@l1-3.ephec-ti.be samaze123@l1-3.ephec-ti.be

```

Une fois le container lancé, nous pouvons lancer notre script `./setup.sh`
On peut donc tester d'envoyer et de recevoir des mails :

-   Entre utilisateurs du même réseau => **POSSIBLE**
-   Entre notre utilisateurs du même réseau vers et depuis un autre serveur mail (gmail, ...) => **PAS POSSIBLE** car notre mail est considérer comme du spam et ne possède pas les validations nécessaires pour le faire.

# 7.2 Sécurisation du service mail

## 7.2.1 Analyse du chiffrement TLS

[A FAIRE]

## 7.2.2 Authentification du domaine

Afin de garantir aux autres utilisateurs Internet que notre domaine est bien configuré pour éviter de servir pour la génération de spam, quatre étapes peuvent être suivies. On retrouve [ici](https://docker-mailserver.github.io/docker-mailserver/latest/config/best-practices/dkim_dmarc_spf/#dmarc) la documentation si vous en avez besoin.

### 7.2.2.1 L'allignement des records MX-PTR-A

Normalement cette étape a déjà été effectuée lors du points [7.1.1](#711-Configuration-au-niveau-du_DNS).

### 7.2.2.2 SPF

Pour ce faire nous avons rajouté cette ligne `IN      TXT     "v=spf1 mx -all"` dans notre fichier de zone ce qui donne :

```dns
$TTL    86400
@               IN      SOA     ns.l1-3.ephec-ti.be. admin.l1-3.ephec-ti.be. (
                                2023041701      ; serial number
                                14400              ; refresh
                                3600            ; retry
                                604800          ; expire
                                86400           ; minimum TTL
                                )
                IN      NS      ns.l1-3.ephec-ti.be.
                IN      A       54.37.15.74
                IN      MX  10  mail.l1-3.ephec-ti.be.
                IN      TXT     "v=spf1 mx -all"
ns              IN      A       54.37.15.74
www             IN      A       54.37.15.74
blog            IN      A       54.37.15.74
_acme-challenge IN      TXT     "mY337FXz0PILDYw762WT4fiYK3Cx4HgPfIMcpO2omX8"
mail            IN      A       54.35.15.74
```

Cette ligne indique que le domaine l1-3.ephec-ti.be enverra des emails depuis son MX uniquement et que tout autre IP doit être rejetée (-all).

### 7.2.2.3 DKIM

Ce mécanisme utilise lui aussi la cryptographie asymétrique : pour vérifier la signature d’un mail, on va donc faire appel à la clé publique correspondante à la clé privée utilisée pour la signature.
On va donc utiliser cette commande `docker exec -it \<CONTAINER NAME\> setup config dkim
` afin de genérer la paire de clés privéée/publique. Après avoir effectué cette commande vous retrouverez un fichier mail.txt (`config/dkim`) contenant le RR à mettre en place dans votre zone DNS afin de mettre à disposition des serveurs votre clé publique.
Voici à quoi devrait maintenant ressembler votre fichier de zone dns :

```dns
$TTL    86400
@               IN      SOA     ns.l1-3.ephec-ti.be. admin.l1-3.ephec-ti.be. (
                                2023041701      ; serial number
                                14400              ; refresh
                                3600            ; retry
                                604800          ; expire
                                86400           ; minimum TTL
                                )
                IN      NS      ns.l1-3.ephec-ti.be.
                IN      A       54.37.15.74
                IN      MX  10  mail.l1-3.ephec-ti.be.
                IN      TXT     "v=spf1 mx -all"
ns              IN      A       54.37.15.74
www             IN      A       54.37.15.74
blog            IN      A       54.37.15.74
_acme-challenge IN      TXT     "mY337FXz0PILDYw762WT4fiYK3Cx4HgPfIMcpO2omX8"
mail            IN      A       54.35.15.74
mail._domainkey IN      TXT     ( "v=DKIM1; h=sha256; k=rsa; "
          "p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAvX0lBU6f6p6L/m5C/pEYgpWlrnRdnu24ilw5YGkVNjgnHxRDqXB+qDxxO/JJTRhWgHNZyiEpF9nryJIX726XFmUm/gXzhUg5C52nLI+vtg0D/g7kqzzVpELzpJVdMJZlKmNkjzU/6Axk0WSrYtFiy9QPVhJzLuPXjZ+yvoty9UIr+acGJfiKQb39sB7WEHAzM/BGkdc0kdibl3"
          "/3ft3fgOUXConSSvltCkngpWdBHxqBX3L85Ix7H54vjtiMAWgv0k4M25ZjLHSOHJyL3TkzBs4u/Y0O1KUrnZoxXc8pjeCM4MfZdkrwAshHxaiUIgaN3EvIf2IOuoWkeEii54LClwIDAQAB" )  ; ----- DKIM key mail for l1-3.ephec-ti.be
```

### 7.2.2.4 DMARC

DMARC permet d’annoncer aux autres serveurs mail ce qu’il faut faire en cas de réception de mail “douteux” (typiquement, en passant pas les checks SPF et DKIM).
[Ce site](https://dmarcguide.globalcyberalliance.org/) va vous permettre de générer votre RR DMARC correspondant à la politique souhaitée. Une fois que vous avez rempli le formulaire, il vous suffit de rajouter ce RR à votre fichier de zone DNS et de redémarrer votre container.

# 7.3 Filtrage du spam
Afin d'activer le filtrage anti spam, il vous suffit de mettre la valeur 1 à la variable ```ENABLE_SPAMASSASSIN``` de votre fichier mailserver.env.