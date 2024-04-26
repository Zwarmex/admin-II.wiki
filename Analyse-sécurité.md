# Schéma réseau

<img src="https://media.discordapp.net/attachments/921010801568010280/1233312674910310441/Schema-reseau-admin-2_1.png?ex=662ca36f&is=662b51ef&hm=69091d7b6e94a77cfd89c4961afb769dffb752d05dacc19986845e594220c73f&=&format=webp&quality=lossless&width=1700&height=1138" alt="Schema réseau de notre entreprise">

## Explication schéma

Nous avons décidé de n'utiliser qu'un seul VPS au lieu des trois initialement prévus lors des tps car dès le départ nous sommes parti sur un seul VPS et nous ne voulions pas tout changer en cours de route. Le fait que nous avons choisi de travailler que sur un VPs nous a aussi facilité la tâche au point de vue du GitHub car nous travaillions que sur un seul user sur un VPS donc tout le code était tout le tmeps à jour.

On peut voir dans les ports publiés que nous ne retrouvons pas le port pour le PHP ni pour la DB. On a choisit de faire ceci afin que notre infrastructure soit sécurisé et afin de limiter la surface d'attaque. Cependant ces deux containers sont joignable dans le réseau même. Pour accéder à la DB, le serveur web communique avec le serveur PHP via le port 9000. Celui ci communique avec la DB via le port 3306. La base de donnée n'est donc pas accessible directement par l'extérieur.

Nous remarquons aussi sur le schéma que nous avons deux subnets :

-   DMZ avec comme plage réseau 10.0.0.0/24
-   DB_NET avec comme plage réseau 10.1.0.0/25

Afin que la base de données soit en communication avec le serveur web, le serveur PHP se trouve dans les deux réseaux afin de servir de passerelles, dans le réseau DMS il a comme IP 10.0.0.5 et dans le réseau DB_NET il a comme IP 10.1.0.5.

## A savoir : Zwarmex = Julien & Samaze123 = Samuel

# Analyse de sécurité

## 1. VPS

### 1.1 Identifier les biens à protéger

Nous possédons 3 VPS.

-   VPS 1 (Samuel)
    -   IP : 54.37.15.74
    -   Services exposés : ssh(22), web(80, 443), dns(53)
-   VPS 2 (Julien)
    -   IP : 54.37.8.109
    -   Services exposés : ssh(22), web(80, 443), dns(53)
-   VPS 3 (Gaetan)
    -   IP : 54.37.13.99
    -   Services exposés : ssh(22), web(80, 443), dns(53)

### 1.2 Lister les vulnérabilités et menaces pesant sur ces biens

Voici les vulnérabilités et les menaces principales :

-   Attaques par force brute sur SSH (Accès non autorisé)
-   Vulnérabilités de sécurité dans les conteneurs (attaques par déni de service)
-   Vulnérabilités spécifiques à l'OS (système d'exploitation) de chaque VPS
-   Vulnérabilités dans les logiciels autres que Docker
-   Vulnérabilités spécifiques à Docker

### 1.3 Evaluer les risques

| #   | Menace                                              | Probabilité | Impact | Estimation du Risque | Contre-Mesure                                                                |
| --- | --------------------------------------------------- | ----------- | ------ | -------------------- | ---------------------------------------------------------------------------- |
| 1   | Attaques par force brute sur SSH                    | Moyenne     | Élevé  | Élevé                | Politique de sécurité renforcée pour SSH, Fail2Ban                           |
| 2   | Vulnérabilités de sécurité dans les conteneurs      | Moyenne     | Élevé  | Élevé                | Surveillance continue des conteneurs Docker                                  |
| 3   | Vulnérabilités spécifiques à l'OS                   | Moyenne     | Élevé  | Élevé                | Mise à jour régulière du système d'exploitation et des logiciels             |
| 4   | Vulnérabilités dans les logiciels autres que Docker | Moyenne     | Élevé  | Élevé                | Mise à jour régulière des logiciels et surveillance des vulnérabilités       |
| 5   | Vulnérabilités spécifiques à Docker                 | Moyenne     | Moyen  | Moyen                | Utilisation de politiques de sécurité Docker, surveillance des images Docker |

### 1.4 Choisir et mettre en œuvre des contre-mesures pour contrer les risques

-   Mise en place d'une politique de sécurité robuste pour les connexions SSH. Changement du port par défaut (22), authentification par clé, et utilisation de Fail2Ban pour bloquer les tentatives d'authentification.
-   Surveillance continue des conteneurs Docker pour détecter les vulnérabilités.
-   Maintien à jour régulier du système d'exploitation et des logiciels pour corriger les vulnérabilités.
-   Mise à jour régulière des logiciels autres que Docker et surveillance des vulnérabilités.
-   Utilisation de politiques de sécurité Docker et surveillance des images Docker pour atténuer les vulnérabilités spécifiques à Docker.

### 1.5 Prévoir les risques résiduels et organiser la réaction en cas d’incident

-   Plan de reprise d'activité (Disaster Recovery Plan) pour minimiser les impacts en cas d'incident.
-   Utilisation de métriques RPO et RTO pour planifier la récupération en cas d'incident.

## 2. Service DNS

### 2.1 Identifier les biens à protéger

Notre serveur DNS. Port : 53 (UDP/TCP)

### 2.2 Lister les vulnérabilités et menaces pesant sur ces biens

Voici les vulnérabilités et les menaces principales :

-   Spoofing DNS (Interception de trafic DNS)
-   Attaques DDoS(altération de réponses DNS)
-   Attaques sur les caches DNS

### 2.3 Evaluer les risques

| #   | Menace                      | Probabilité | Impact | Estimation du Risque | Contre-Mesure                                |
| --- | --------------------------- | ----------- | ------ | -------------------- | -------------------------------------------- |
| 1   | Spoofing DNS                | Faible      | Moyen  | Moyen                | Utilisation de DNSSEC                        |
| 2   | Attaques DDoS               | Moyenne     | Moyen  | Moyen                | Mise en place de protections anti-DDoS       |
| 3   | Attaques sur les caches DNS | Moyenne     | Moyen  | Moyen                | Surveillance continue, utilisation de DNSSEC |

### 2.4 Choisir et mettre en œuvre des contre-mesures pour contrer les risques

-   Utilisation de DNSSEC pour sécuriser les réponses DNS.
-   Mise en place de protections contre les attaques DDoS, en s'appuyant sur la politique anti-DDoS de OVH.
-   Surveillance continue et utilisation de DNSSEC pour protéger contre les attaques sur les caches DNS.

### 2.5 Prévoir les risques résiduels et organiser la réaction en cas d’incident

-   Surveillance du Trafic DNS : Mise en place de systèmes de surveillance pour détecter toute anomalie dans le trafic DNS, telles que des pics de requêtes ou des réponses inhabituelles.
-   Procédures de Réaction aux Attaques DDoS : Développement de procédures spécifiques pour réagir aux attaques DDoS, notamment en redirigeant le trafic vers des serveurs de secours ou en filtrant le trafic malveillant.

## 3. Service Web

### 3.1 Identifier les biens à protéger

Notre serveur Web. Ports : 80 (HTTP), 443 (HTTPS)

### 3.2 Lister les vulnérabilités et menaces pesant sur ces biens

Voici les vulnérabilités et les menaces principales :

-   Injections SQL
-   Cross-Site Scripting (XSS)
-   Déni de service
-   Vol de données, défacement de site web, etc.

### 3.3 Evaluer les risques

| #   | Menace                     | Probabilité | Impact | Estimation du Risque | Contre-Mesure                                                       |
| --- | -------------------------- | ----------- | ------ | -------------------- | ------------------------------------------------------------------- |
| 1   | Injections SQL             | Moyenne     | Élevé  | Élevé                | Sécurisation du code applicatif, éventuellement pare-feu applicatif |
| 2   | Cross-Site Scripting (XSS) | Faible      | Moyen  | Moyen                | Sécurisation des configurations des serveurs web                    |
| 3   | Déni de service            | Moyenne     | Moyen  | Moyen                | Surveillance et prévention des attaques DoS, utilisation de HTTPS   |

### 3.4 Choisir et mettre en œuvre des contre-mesures pour contrer les risques

-   Sécurisation du code applicatif pour prévenir les injections SQL, en travaillant au niveau du développement logiciel.
-   Éventuellement, ajouter un pare-feu applicatif pour renforcer la sécurité contre les injections SQL.
-   Sécurisation des configurations des serveurs web pour prévenir les attaques XSS.
-   Surveillance et prévention des attaques par déni de service.
-   Utilisation de HTTPS pour sécuriser les communications web.

### 3.5 Prévoir les risques résiduels et organiser la réaction en cas d’incident

-   Détection et Réaction aux Attaques Web : Installation de systèmes de détection d'intrusion pour surveiller en temps réel les attaques contre les services web. Des mécanismes de réaction automatique peuvent être mis en place pour bloquer les adresses IP malveillantes.
-   Plan de Restauration de Sites Web : Élaboration d'un plan détaillé pour restaurer les sites web en cas de compromission, y compris la restauration à partir de sauvegardes et la vérification de l'intégrité du code source.

## 4. Service Mail

### 4.1 Identifier les biens à protéger

Nous possédons un serveur DNS (container). Ports : 25 (SMTP), 143 (IMAP), 993 (IMAPS)

### 4.2 Lister les vulnérabilités et menaces pesant sur ces biens

Voici les vulnérabilités et les menaces principales :

-   Spam entrant
-   Spam sortant (et la réputation du domaine mail)
-   Phishing (Vol de données sensibles)
-   Attaques par force brute sur les comptes mail (compromission de comptes mail)

### 4.3 Evaluer les risques

| #   | Menace                                        | Probabilité | Impact | Estimation du Risque | Contre-Mesure                                |
| --- | --------------------------------------------- | ----------- | ------ | -------------------- | -------------------------------------------- |
| 1   | Spam entrant                                  | Moyenne     | Moyen  | Moyen                | Filtres anti-spam avancés                    |
| 2   | Spam sortant (réputation du domaine mail)     | Faible      | Moyen  | Moyen                | Utilisation de SPF, DKIM, etc.               |
| 3   | Phishing                                      | Faible      | Élevé  | Moyen                | Sensibilisation et surveillance              |
| 4   | Attaques par force brute sur les comptes mail | Moyenne     | Moyen  | Moyen                | Renforcement des politiques de mots de passe |

### 4.4 Choisir et mettre en œuvre des contre-mesures pour contrer les risques

-   Filtres anti-spam et anti-phishing avancés pour prévenir le spam entrant et sortant.
-   Utilisation de SPF, DKIM, etc., pour améliorer la réputation du domaine mail.
-   Renforcement des politiques de mots de passe et surveillance des tentatives de connexion suspectes.

### 4.5 Prévoir les risques résiduels et organiser la réaction en cas d’incident

-   Surveillance des Activités Anormales : Mise en place de systèmes de surveillance pour détecter les activités suspectes sur les serveurs de messagerie, telles que l'envoi massif de courriels ou les tentatives répétées de connexion.
-   Réponse aux Incidents de Sécurité : Développement de procédures pour répondre rapidement aux incidents de sécurité liés au service de messagerie, notamment en bloquant les comptes compromis et en alertant les utilisateurs concernés.
