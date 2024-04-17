**Pour tout ce qui est Docker Swarm et Docker Stack notre code se trouve sur ce répository : https://github.com/Zwarmex/woodytoys-admin2**

# Éléments clés de Docker Swarm

| Elément | Description                                                                                                                                          |
| :-----: | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
|  Host   | Un ordinateur individuel exécutant Docker.                                                                                                           |
|  Node   | Un host qui participe à un Docker Swarm. Un node peut être un manager ou un worker.                                                                  |
| Service | Une application ou un ensemble d’applications conteneurisées déployées sur un Docker Swarm.                                                          |
| Manager | Un node responsable de la gestion de l’essaim, y compris l’ajout et la suppression de nodes, la planification des tâches et la gestion des services. |
| Worker  | Un node qui exécute les tâches des services.                                                                                                         |
|  Task   | Une instance d’un conteneur exécuté sur un node.                                                                                                     |

Nous avons 3 VPS à disposition. Un des trois sera considéré comme `manager` alors que les deux autres seront considérés comme `worker`. Lorsque nous voudrons voir les machines comprises dans notre docker swarm, nous effectuerons la commande `docker service ls`. Afin que ce soit plus facile de ronnaitre quelle est quelle machine nous vous conseillez de changer le nom de chacune :

```bash
sudo hostnamectl set-hostname
```

> Et si vous voulez ne plus avoir de warnings liés au hostname (exemple, lorsque vous tapez sudo), vous devrez aussi modifier le fichier /etc/hosts.

# 1. Publier une image Docker sur dockerHub

Avant de continuer le tp, il faut s'assurer d'avoir un compte sur [Docker Hub](https://hub.docker.com/).

## 1.1. Construire votre image docker

On va ici construire notre propre image docker. On va partir d'un ```Dockerfile]]]

```dockerfile
FROM nginx:1.25.4

COPY ./index.html /usr/share/nginx/html/
```

Notez qu’on n’a pas modifié la configuration de Nginx car sa configuration par défaut nous suffira. Cependant, nous allons rajouter une petite page HTML afin de personnaliser un peu notre image.

Pour rappel, vous pouvez builder votre image comme cela (notez qu’on inclut votre user docker hub pour plus de simplicité par la suite).

docker build -t votre_user_sur_docker_hub/image_name:version .

1.2. Publication de votre Image Docker
docker login

(Il vous demandera vos user & password de votre compte docker hub )

docker push votre_user_sur_docker_hub/image_name:version

Et c’est aussi simple que ca ;) Pour vérifier : vous pouvez checker votre compte dockerhub et lancer un `docker run -p 8080:80 user/image:version’ sur un autre VPS.

# 2. Mise en place de votre Swarm

Ce chapitre est fortement inspiré du tuto officiel, nous vous invitons à vous y référez si quelque chose ici semble incomplète.

## 2.1. Initialisation

Pour initialiser un Swarm, il suffit de taper, dans votre premier VPS:

docker swam init

Faites bien attention à l’output de cette commande ; vous y trouverez la commande à taper sur vos autres VPS pour qu’ils puissent rejoindre le cluster. Cette commande sera du type :

docker swarm join <token>

Vous pouvez rajouter également rajouter des nodes qui seraient derrière un NAT, tel que votre ordinateur. Cependant, il est possible que les restrictions EPHEC ne vous le permettent pas de le faire lors du TP.

Pour voir si votre docker host fait bien partie d’un Docker Swarm, vous pouvez taper ceci:

docker info (et regardez dans la section 'swarm')

## 2.2. Gestion des Node

Vous avez donc des nodes ‘manager’ et des nodes ‘worker’. Seuls les nodes ‘manager’ gèrent le Swarm, il est impératif d’être sur un node ‘manager’ pour configurer des choses concernant le swarm.

Vous pouvez taper docker node ls pour lister les nodes. docker node promote ou docker node demote pour changer le type d’un node. Note: si vous avez rajouté votre propre ordi au cluster, évitez de le promouvoir (ou de le laisser promu à la fin du TP), ca pourrait vous jouer des tours (car les nodes ‘manager’ sont crutiaux pour le fonctionnement du cluster et s’il en manque trop, le cluster ne sais plus quoi faire).

Prenez un peu le temps de comprendre l’output de docker node ls et comment changer le type d’un node. Regardez un peu les commandes possibles avec docker node pour voire lesquelles peuvent être utiles.

## 2.3. Docker Service

Un Service Swarm est une abstraction qui regroupe un ou plusieurs conteneurs identiques, appelés tâches, qui peuvent tourner sur un même node ou plusieurs.

Pour créer (ou modifier) un service, vous allez utiliser docker service, par exemple, pour créer un service appelé ‘web’ et répliqué 2 fois:

`docker service create --name web -p 8080:80 --replicas 2 votre_user/votre_image:version`

Sur quels nodes vont être exécuté ce service ? Explorer un peu cette question en utilisant les commandes suivante:

```
docker service ls
docker service --pretty inscpect <votre_service>
docker ps # sur les différents VPS
```

Notez qu’on a publié un port, mais sur quel VPS ? Tous les VPS du cluster ou seulement sur les VPS qui font tourner ce Nginx ?

Pour modifier des paramètres de votre service, vous pouvez évidemment le supprimer (docker service rm votre_service) et le recréer avec les nouveaux paramètres (un réplicas de plus, une nouvelle image, …). Ca marchera mais ce n’est pas très efficace et surtout ca implique de devoir stopper votre service, de le rendre indisponible le temps du redémarage… Et ca, c’est exactement ce qu’on cherche à éviter !

Heureusement Docker Swarm à une solution pour ca: docker service update qui va vous permettre de mettre à jour un service en cours d’execution, par exemple :

`docker service scale <votre_service>=3` pour que votre_service passe à 3 replica ou `docker service --image=<votre_nouvelle_image> <votre_service>` pour mettre à jour votre image.

Par défaut, ces mises à jour, auront lieu une à la fois et s’arrêtera si l’une des mises à jour ne s’est pas bien passé. Il y a moyen de configurer tout ça, comme par exemple de mettre en place des ‘checks’ qui permettront de s’assurer qu’une mise à jour c’est bien passé avant de passer à la suivante. Mais nous ne verrons pas cela dans le cadre de ce TP (il s’agit des ‘healthcheck’ et paramètres de ‘rolling update’ pour ceux/celles qui seraient intéressé·es).

Afin de manipuler tout ca, vous pouvez couper docker sur votre VPS (plus pratique que d’éteindre le VPS ;) afin de voir comment votre service réagit. Pour couper docker, il suffit de taper sudo systemctl stop docker (remplacez ‘stop’ par ‘start’ ou ‘status’ pour le redémarrer ou voir son status)

Prenez le temps de vous approprier cela. Explorez docker service ainsi que les options qu’il propose (superficiellement car c’est très large). Essayez de “re-scaler” un service ou le mettre à jour. Que ce passe t’il si vous stoppez un node ? Et si vous aviez ‘scalé’ votre service à un seul replica et que vous stoppiez le node sur lequel il tourne ?

## 2.4. Résumé des commandes

`docker swarm` pour créer et rejoindre le cluster

`docker node` pour gérer les nœuds constituant le cluster

`docker service` pour gérer les services tournant sur votre cluster

# 3. DNS Round robin

Vous avez pu vous rendre compte de la résilience offerte par cette configuration si l’une des machines venait à disparaitre. Le loadbalancer intégré à Docker Swarm vous permet d’avoir un point d’entrée unique (n’importe quel VPS) pour accéder à votre service, même si il ne tourne pas sur ce VPS.

Oui, mais … Que ce passe t’il si ce point d’entrée est justement celui qui n’est plus accessible (ou trop surchargé pour répondre) ? Tout d’abord, dans un cas réel, on s’arrangerait pour que ce “point d’entrée” soit le plus fiable possible, notamment en configurant ce node pour qu’aucune tâche ne lui soit attribuée. C’est d’ailleurs la configuration préconisée par Docker pour tout les nodes “manager” (afin qu’ils ne soient pas surchargés et qu’ils puissent remplir leur rôles de gestionnaire du Swarm).

Mais il existe d’autre méthodes, une assez simple (mais comportant des limitations) est le dns round-robin. Cela consiste simplement a avoir plusieurs RR de type A pour votre FQDN (avec des IP différente), exemple:

```dns
   fr.pool.ntp.org. 150 IN A 88.191.228.144
   fr.pool.ntp.org. 150 IN A 193.55.167.2
   fr.pool.ntp.org. 150 IN A 5.135.152.40
```

Mettez en place un round-robin sur votre DNS.

# 4. Pour aller plus loin:

Cette partie revient sur des éléments qui, pour plus de facilité, ont été omis. Cette partie n’est pas obligatoire, mais sera certainement liée à des bonus.

## 4.1. Sécurité

Notre Docker swarm est établis entre des VPS publique, accessible de tous, il convient donc de sécuriser les échanges entre les nodes en utilisant --opt encrypted (cf documentation officielle).

## 4.2. Configuration (et secrets)

On a fait le choix, pour simplifier le TP, de construire une image avec nos configurations (ici la page html), mais il peut être intéressant de garder l’image docker la plus générique possible et d’avoir la configuration séparément… Un peu comme lorsqu’on utilisait un ‘bind mount’, sauf qu’ici, Docker Sarm à une solution pour ca, il s’agit de docker config (ou docker secret qui fonctionnent un peu sur le même principe mais hash les données pour plus de sécurité).

Rendez-vous sur la documentation officielle (et sinon essayez docker config [cmd] --help) pour comprendre comment ca marche et gérer votre config de la bonne manière.

## 4.3 Woodytoys

Vous pouvez aussi commencer à déployer woodytoy sur docker swarm. Quelles sont les limitations ou les difficultés rencontrées ?
