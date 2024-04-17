# A REGARDER : CDN NE VEUT PAS

# 1. Docker Stack

Docker Stack, c’est simplement Docker Compose pour Swarm. Un docker-compose.yml classique peut être lancé avec docker stack (la commande complète est `docker stack -c docker-compose.yml <votre_stack>` ).

## 1.1 Woodytoys sur Swarm

Pour que l'on puisse dépoloyer woodytoys sur swarm nous devons effectuer quelques changements dans notre `docker-compose.yml`.
Afin que l'on reparte tous du même endroite, voici le fichier donné par les profs :

```docker
version: "3.9"

services:
  db:
    build: ./database
    cap_add:
      - SYS_NICE
    restart: always
    environment:
      - MYSQL_DATABASE=woody
      - MYSQL_ROOT_PASSWORD=pass
    ports:
      - '3306:3306'

  api:
    build: ./api
    restart: always
    links:
      - "db"

  front:
    build: ./front

  reverse:
    build: ./reverse-proxy
    ports:
      - "80:8080"
    depends_on:
      - front
      - api
```

Modifications à apporter :

-   Changement de la directive build pour les images par image.
-   Suppression de la directive links dans le service api. Elle n'est plus nécessaire car Docker Compose gère automatiquement la résolution des noms de service dans le réseau créé.
-   Ajout de la directive depends_on dans le service api pour spécifier que ce service dépend du service db.
-   Définition d'un réseau overlay nommé woody_net pour connecter tous les services.
-   Ajout de la directive deploy pour chaque service avec une politique de redémarrage spécifiée.

Afin de changement la première directive, le prof nous a mis à disposition les images via docker hub.

Voici le fichier `docker-compose.yml` une fois les changements effectués :

```docker
version: "3.9"

services:
  db:
    image: xdubruille/woody_database:latest
    cap_add:
      - SYS_NICE
    restart: always
    environment:
      - MYSQL_DATABASE=woody
      - MYSQL_ROOT_PASSWORD=pass
    ports:
      - '3306:3306'
    networks:
      - woody_net
    deploy:
      restart_policy:
        condition: any

  api:
    image: xdubruille/woody_api:latest
    restart: always
    networks:
      - woody_net
    deploy:
      restart_policy:
        condition: any
  front:
    image: xdubruille/woody_front:latest
    networks:
      - woody_net
    deploy:
      restart_policy:
        condition: any

  reverse:
    image: xdubruille/woody_rp:latest
    ports:
      - "80:8080"
    depends_on:
      - front
      - api
    networks:
      - woody_net
    deploy:
      restart_policy:
        condition: any
networks:
  woody_net:
    driver: overlay
```

Vous verrez, qu’en utilisant ce code, vous aurez des ralentissements ‘artificiel’ qui ont été rajouté afin de simuler une surcharge; il est bien évidement, pas prévu de changer ces valeurs pour résoudre le problème ;) Par exemple le serveur Flask (s’occupant de l’API) est limité à une seule connexion simultanée, le front est ‘throtlé’ et la base de données est aussi limité à une seule connexion.

Lorsque l'on clique sur le bouton "slow static" et que nous regardons la console web tools voici ce que l'on remarque :

<img src="https://cdn.discordapp.com/attachments/921010801568010280/1229770331019935845/Capture_decran_2024-04-16_a_14.27.11.png?ex=6630e3de&is=661e6ede&hm=0dad7ec997e5b5ddca0e58c23c6ee95beec254106586181db8bacd72ed2ef09f&" alt="Web tools network">

On voit effectivement que le serveur met énormément de temps pour nous répondre. Et voici le résultat avec un `time wget` :

<img src="https://cdn.discordapp.com/attachments/921010801568010280/1229771195377909820/Capture_decran_2024-04-16_a_14.31.36.png?ex=6630e4ad&is=661e6fad&hm=0bd04d68927b53bb5304f098456820ca7d64679e02fa726ed9c167263d36ed9e&" alt="time wget capture">

Lorsque l'on regarde les services déployer on remarque qu'il n'y a qu'un seul replicas, nous allons essayer d'augmenter ce nombre afin de voir si ça arrange le problème.

<img src="https://cdn.discordapp.com/attachments/921010801568010280/1229771837953671228/Capture_decran_2024-04-16_a_14.33.59.png?ex=6630e546&is=661e7046&hm=bed6afae3a152482c556f58bcc8c8192ef2e21a284aace10ceabf01fa199f9ce&" alt="docker service ls capture">

Observez et identifiez ces limitations à l’aide d’outils comme la console web ou en faisant un `time wget <votre_url>`. Puis augmentez le nombre de replicas (note : vous ne devez pas stopper pour la mettre à jour).

-   Est-ce que ça règle les soucis ?
    -   Non cela ne règle pas les ralentissements.
-   Quelle sont les limitations ? Soyez critique (les limitations artificielle ne sont peut-être pas représentative de la réalité ?)
    -   serveur Flask (s’occupant de l’API) est limité à une seule connexion simultanée
    -   le front est ‘throtlé’
    -   base de données est aussi limité à une seule connexion.
        > Non les limitations artificielles ne reflètent pas du tout la réalité.

# 2. Mise en place d'un cache

Plusieurs types de stratégies, ici on va utiliser “cache aside”. Dans le cadre de ce TP, il vous est proposé d’utiliser ‘Redis’. Redis est une base de données clé-valeur ‘in-memory’ (i.e. qui fonctionne, par defaut, en cache). En plus ultra rapide, Redis permet d’enregistrer une valeur avec un temps d’expiration et ca nous sera très utile pour configurer notre cache !

Par exemple, en python:

```python
import redis

r = redis.Redis(host='redis', port=6379, db=0)

# Enregistre la value 'value' dans la clé 'key' pour une durée de 60 seconde
r.setex('key', 60, 'value')

# Récupère la valeur de 'key' (renvoie None si elle n'existe pas/plus)
value = r.get('key')
```

Rajoutez dans votre docker-compose.yml un service redis adaptez le code du back pour qu’il l’utilise (au moins pour un endpoint).
Voici donc le code du docker-compose après modification :

```docker
version: "3.9"

services:
  db:
    image: xdubruille/woody_database:latest
    cap_add:
      - SYS_NICE
    restart: always
    environment:
      - MYSQL_DATABASE=woody
      - MYSQL_ROOT_PASSWORD=pass
    ports:
      - '3306:3306'
    networks:
      - woody_net
    deploy:
      replicas: 3
      restart_policy:
        condition: any

  api:
    image: xdubruille/woody_api:latest
    restart: always
    networks:
      - woody_net
    deploy:
      replicas: 3
      restart_policy:
        condition: any
  front:
    image: xdubruille/woody_front:latest
    networks:
      - woody_net
    deploy:
      replicas: 3
      restart_policy:
        condition: any

  reverse:
    image: xdubruille/woody_rp:latest
    ports:
      - "80:8080"
    depends_on:
      - front
      - api
    networks:
      - woody_net
    deploy:
      replicas: 3
      restart_policy:
        condition: any

  redis:
    image: redis:latest
    networks:
      - woody_net
    deploy:
      replicas: 3
      restart_policy:
        condition: any
networks:
  woody_net:
    driver: overlay
```

Et voici le code pour notre api modifié pour prendre en charge redis :

```python
from flask import Flask
from datetime import datetime
import redis

from utils import get_last_product, launch_server, make_some_heavy_computation

app = Flask('my_api')

# Connexion à Redis
r = redis.Redis(host='redis', port=6379, db=0)

@app.get('/api/ping')
def ping():
    return 'ping'

@app.get('/api/slow_static')
def slow_static():
    # Vérifie si la valeur est déjà en cache
    cached_result = r.get('slow_static_result')
    if cached_result:
        return cached_result

    # Si la valeur n'est pas en cache, effectue l'opération coûteuse et met en cache le résultat
    result = make_some_heavy_computation()
    r.setex('slow_static_result', 60, result)  # Cache la valeur avec une expiration de 60 secondes
    return result

@app.get('/api/slow_dynamic')
def slow_dynamic():
    # Pour cet endpoint dynamique, nous ne pouvons pas utiliser de cache
    result = make_some_heavy_computation()
    return f'{datetime.now()}: {result}'

@app.get('/api/fast')
def fast():
    # Mettre en cache les résultats pour cet endpoint
    cached_result = r.get('fast_result')
    if cached_result:
        return cached_result

    result = f'fast: {datetime.now()}'
    r.setex('fast_result', 60, result)  # Cache la valeur avec une expiration de 60 secondes
    return result

@app.post('/api/database')
def products():
    # Cet endpoint est peut-être dynamique, donc nous ne le mettons pas en cache
    return f'db: {datetime.now()} - {get_last_product()}'

if __name__ == "__main__":
    launch_server(app, host='0.0.0.0', port=5000)

```

Une fois ces changements effectués il suffit de redéployer notre stack `docker stack deploy -c docker-compose.yml <nom-de-votre-stack>`

-   Est-ce que ça améliore ?
    -   OUI
-   de combien ?
    -   On passe de 10.05s à 38ms

<img src="https://cdn.discordapp.com/attachments/921010801568010280/1230079129555308585/Capture_decran_2024-04-17_a_10.52.12.png?ex=66320376&is=661f8e76&hm=a1024f83e54f0f97413a2f456ac9138ae74d9784b4dd4cc9fa76f5ead7a5927c&">

# 3. CDN

Un CDN (Content Delivery Network) est un réseau de serveurs répartis géographiquement. Son objectif principal est d’accélérer la diffusion de contenu sur Internet. En utilisant un serveur proche, le contenu est livré plus rapidement, ce qui réduit la latence et améliore l’expérience de l’utilisateur.

Les solutions habituelles de CDN (tel que cloudflare) impliquent souvent de leur donner la gestion de sa zone DNS, ainsi ils peuvent rediriger vers une copie proche (mise en cache sur un de leur serveur). Pour des raisons techniques principalement (il faut souvent avoir accès à la zone du premier sous-domaine, ce qui est compliqué ici), on va partir sur l’utilisation d’un CNAME pour gérer toutes vos ressources statiques.

Une solution gratuite permettant de faire est ‘gcore’. Il vous faudra donc y créer un compte et suivre [cette procédure](https://gcore.com/docs/cdn/cdn-resource-options/general/create-and-set-a-custom-domain-for-the-content-delivery-via-cdn).

<img src="https://cdn.discordapp.com/attachments/921010801568010280/1230079129324617729/Capture_decran_2024-04-17_a_10.22.07.png?ex=66320376&is=661f8e76&hm=9f7cf4deadf02386fb64291625c81d90f0859c5f2fe439dd057ebb8af4acefdd&">
<img src="https://cdn.discordapp.com/attachments/921010801568010280/1230079128988942347/Capture_decran_2024-04-17_a_10.22.01.png?ex=66320376&is=661f8e76&hm=4b06ddef17cbe0340fdcdce76a00a4e3cf15e62082d06fee0e55258123dd22b1&">
<img src="https://media.discordapp.net/attachments/921010801568010280/1230081302951104542/Capture_decran_2024-04-17_a_11.03.52.png?ex=6632057c&is=661f907c&hm=556e4cc00b6e4dde188f1d3d225f0a4b58aea9f27efcd2ec833a6c0d724bba9c&=&format=webp&quality=lossless&width=1100&height=552">
<img src="https://cdn.discordapp.com/attachments/921010801568010280/1230079129819545610/Capture_decran_2024-04-17_a_10.52.54.png?ex=66320376&is=661f8e76&hm=66fccd3128d1869bb3e2393c4270dcd626e12644255014e142a6ce2629f04296&">

Temps de charge sans le CDN :
<img src="https://media.discordapp.net/attachments/921010801568010280/1230079162828460082/load-sans-cdn.png?ex=6632037e&is=661f8e7e&hm=117d1de734aea6338c7ce98df9f3b991e89d9e1751930d1985c07cf7d38b6c43&=&format=webp&quality=lossless&width=2160&height=1130">

Temps de charge avec le CDN :
<img src="https://media.discordapp.net/attachments/921010801568010280/1230103831975694446/Capture_decran_2024-04-17_a_12.32.12.png?ex=66321a77&is=661fa577&hm=ec85c33d83e1d48807ced86ada9508441abe571fc751687f53db5fb9fc0ca4e3&=&format=webp&quality=lossless&width=2160&height=112">

# 4. Load balancer

Jusqu’à présent, nous avions utilisé le load balancer intégré de Docker Swarm combiné avec Nginx (pour les redirections). Aujourd’hui, nous allons mettre en place Traefik afin de remplacer ces deux éléments. [DOCUMENTATION OFFICIELLE](https://doc.traefik.io/traefik/v1.7/user-guide/swarm-mode/)

# 5. Database

La base de données reste un bottleneck. Dans le cadre de ce TP, on aura pas l’occasion de mettre en place une des solution possible, mais pouvez vous en expliquer une ?

**Cache de base de données** : Certaines bases de données prennent en charge le cache intégré pour stocker les résultats de requêtes fréquentes en mémoire. Par exemple, MySQL offre le moteur de stockage InnoDB qui prend en charge le cache de requêtes.
