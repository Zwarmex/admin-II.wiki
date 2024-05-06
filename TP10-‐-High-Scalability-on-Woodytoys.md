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

# 2. Communication asynchrone

Ce système (RabbitMQ ou autre) permet de :

-   Décloupler vos services: vos microservices deviennent donc plus independant.
-   De rendre votre système plus résilent: si l’un des services lache, votre application peut continuer.
-   De gérer les pics (temporaire) de demande : car un pic remplis juste la file d’attente sans ‘noyer’ le système.
-   D’avoir une scalabilité indépendante: Par exemple un service peut remplire la file et 10 autres peuvent en traiter les messages …

RabbitMQ est comme une boite aux lettres, un bureau de poste et le facteur. Il accepte, stocke et transmet les données. Voici le jargon de RabbitMQ :

-   Producing : cela ne signifie rien d'autres qu'envoyer. Le programme qui envoie les messages s'appelle un producer.
-   Queue : c'est le nom de la boite postale. Les messages sont stockés dans ces queue. La queue n'est limitée que par la RAM et la mémoire de l'hôte.
-   Consuming : C'est le programme qui va attendre de recevoir les messages.

Les trois ne sont pas obligé de se trouver sur le même hôte. Une application peut être Producer et Consumer au même moment.

<img src="https://cdn.discordapp.com/attachments/873631545431302235/1236231924196835368/image.png?ex=66374232&is=6635f0b2&hm=a2551dc82f0a83865c7be4ae617e2c3d6eea710c9a4015d9497f2cc65663bbb8&" alt="Schéma fonctionnement RabbitMQ">

P = Producer C = Consumer

On va donc l'implémenter dans les apis demandeuses comem par exemple l'api order.

Voici comment faire, on va déjà rajouter 'pika' et 'json' dans le fichier requirements.txt comme ça lorsque l'on créera nos images, toutes les dépendences nécessaires seront téléchargées. Maintenant on va devoir initialiser RabbitMQ. Pour ce faire nous avons besoin de deux choses :

-   Un producer (Container RabbitMQ qui va aller récupérer les valeurs et les mettre dans la queue afin que l'api y ait directement accès)
-   Un consumer (API order et peut-être product)

Voici le code du producer (container RabbiMQ) :

```python
import pika
import json
from woody import create_order
from time import sleep

# Connexion à RabbitMQ
connection = pika.BlockingConnection(pika.ConnectionParameters(host='localhost'))
channel = connection.channel()

# Déclaration de la file d'attente
channel.queue_declare(queue='order_queue', durable=True)

def send_data_to_queue(data):
    channel.basic_publish(exchange='', routing_key='order_queue', body=json.dumps(data), properties=pika.BasicProperties(delivery_mode=2))

def create_and_send_order(product):
    # Créer une commande en utilisant la fonction create_order du module woody
    order_id = create_order(product)

    # Créer un message à envoyer à la file d'attente
    message = {
        'order_id': order_id,
        'product': product,
        'timestamp': str(datetime.now())
    }

    # Envoyer les données à la file d'attente
    send_data_to_queue(message)

if __name__ == "__main__":
    while True:
        # Créer une commande et l'envoyer à la file d'attente
        create_and_send_order("Product Example")
        sleep(5)  # Attendre 5 secondes avant de créer une nouvelle commande
```

Et le code du consumer (container woodytoys_order_services) :

```python
from flask import Flask, request
import redis
import woody
from datetime import datetime
import uuid
import pika
import json

app = Flask('order_service')
redis_db = redis.Redis(host='redis', port=6379, db=0)

# Connexion à RabbitMQ
connection = pika.BlockingConnection(pika.ConnectionParameters(host='rabbitmq'))
channel = connection.channel()

# Déclaration de la file d'attente
channel.queue_declare(queue='order_queue', durable=True)

def callback(ch, method, properties, body):
    order_data = json.loads(body)
    order_id = order_data['order_id']
    product = order_data['product']
    timestamp = order_data['timestamp']

    # Process the order
    process_order(order_id, product)

    print(f"Order {order_id} processed successfully at {timestamp}")

# Définition du consommateur
channel.basic_consume(queue='order_queue', on_message_callback=callback, auto_ack=True)

@app.route('/api/orders/do', methods=['GET'])
def create_order():
    product = request.args.get('product')
    order_id = str(uuid.uuid4())

    # Envoie du message à RabbitMQ
    order_data = {
        'order_id': order_id,
        'product': product,
        'timestamp': str(datetime.now())
    }
    channel.basic_publish(exchange='', routing_key='order_queue', body=json.dumps(order_data), properties=pika.BasicProperties(delivery_mode=2))  # make message persistent

    return f"Your process {order_id} has been created"

@app.route('/api/orders/', methods=['GET'])
def get_order():
    order_id = request.args.get('order_id')
    status = woody.get_order(order_id)
    return f'order "{order_id}": {status}'

def process_order(order_id, order):
    status = woody.make_heavy_validation(order)
    woody.save_order(order_id, status, order)

if __name__ == "__main__":
    # Démarrer la consommation des messages de la file d'attente
    channel.start_consuming()

    # Démarrer l'application Flask
    app.run(host='0.0.0.0', port=5004)
```

# 3. Api Gateway

Afin de protéger notre API contre un utilisation abusive, voici la partie de code à implémenter dans le reverse proxy Nginx

```nginx
limit_req_zone $binary_remote_addr zone=client_ip_10rs:1m rate=1r/s;
limit_req_zone $http_apikey        zone=apikey_200rs:1m   rate=200r/s;
```
