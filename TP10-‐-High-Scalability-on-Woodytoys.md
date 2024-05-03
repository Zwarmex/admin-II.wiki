# LE CODE DU TP SE TROUVE [ICI](https://github.com/Zwarmex/woodytoys-admin2)

# 1. Microservices

Pour ce faire nous allons découper nos endpoints en plusieurs container docker :

-   /api/time
-   /api/product
-   /api/heavy
-   /api/order

Cela permet d’allouer des ressources de manière plus précise et efficace aux services les plus sollicités, sans gaspiller des ressources pour les services moins utilisés.

Voici donc notre fichier Dockercompose.yml après les changements :

```yml
version: '3.9'

services:
    db:
        image: zwarmex/woody_database:latest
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

    product_service:
        image: zwarmex/woody_api_product:latest
        networks:
            - woody_net
        depends_on:
            - db
        deploy:
            replicas: 3
            restart_policy:
                condition: any

    misc_service:
        image: zwarmex/woody_api_misc:latest
        networks:
            - woody_net
        deploy:
            replicas: 3
            restart_policy:
                condition: any

    order_service:
        image: zwarmex/woody_api_order:latest
        networks:
            - woody_net
        depends_on:
            - product_service
            - misc_service
        deploy:
            replicas: 3
            restart_policy:
                condition: any

    front:
        image: zwarmex/woody_front:latest
        networks:
            - woody_net
        depends_on:
            - reverse
        deploy:
            replicas: 3
            restart_policy:
                condition: any

    reverse:
        image: zwarmex/woody_rp:latest
        ports:
            - '80:8080'
        networks:
            - woody_net
        depends_on:
            - api
            - front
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

Nous devons donc aussi changer notr ereverse proxy comme suit :

```nginx
server {
  listen 8080;

  location ~ /api/misc/(.*) {
    proxy_pass http://misc_service:5002;
  }

  location ~ /api/products/(.*) {
    proxy_pass http://product_service:5003;
  }

  location ~ /api/orders/(.*) {
    proxy_pass http://order_service:5004;
  }

  location / {
    proxy_pass http://front:80;

    # This limit has to stay because it's used to simulate a high traffic situation
    limit_rate 300k;
  }
}
```

Problème de wildcard pour le RP (j'ai oublié le ~ devant pour prévenir que ce sera une regex)