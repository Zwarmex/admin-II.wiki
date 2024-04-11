# Schéma réseau

<img src="https://cdn.discordapp.com/attachments/921010801568010280/1227961282561441856/Capture_decran_2024-04-11_a_14.38.52.png?ex=662a4f10&is=6617da10&hm=0c9561169b1e8e8061af99809993a83963a34cd9a1d6a668a29ad8a7b7ce9014&" alt="Schema réseau de notre entreprise">

# 1. VPS

## 1.1 Identifier les biens à protéger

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

## 1.2 Lister les vulnérabilités et menaces pesant sur ces biens

Voici les vulnérabilités et les menaces principales :

-   Attaques par force brute sur SSH (Accès non autorisé)
-   Vulnérabilités de sécurité dans les conteneurs (attaques par déni de service)

## 1.3 Evaluer les risques

| #   | Menace                                                        | Probabilité | Impact | Estimation du Risque | Contre-Mesure                               |
| --- | ------------------------------------------------------------- | ----------- | ------ | -------------------- | ------------------------------------------- |
| 1   | Attaques par force brute sur SSH (Hôtes Docker)               | Moyenne     | Élevé  | Élevé                | Politique de sécurité renforcée pour SSH    |
| 2   | Vulnérabilités de sécurité dans les conteneurs (Hôtes Docker) | Moyenne     | Élevé  | Élevé                | Surveillance continue des conteneurs Docker |

## 1.4 Choisir et mettre en oeuvre des contre-mesures pour contrer les risques

-   Mise en place d'une politique de sécurité robuste pour les connexions SSH. Changement du port par défaut (22), choisir un mot de passe robuste et de longueur suffisante. Désactiver l'accès à root en ssh et ne laisser que l'accès à un user avec le moins de privillège possible.
-   Surveillance continue des conteneurs Docker pour détecter les vulnérabilités.

## 1.5 Prévoir les risques résiduels et organiser la réaction en cas d’incident (détection, réaction et récupération)

-   Plan de reprise d'activité (Disaster Recovery Plan) pour minimiser les impacts en cas d'incident.
-   Utilisation de métriques RPO et RTO pour planifier la récupération en cas d'incident.

# 2. Service DNS

# 3. Service Web

## 3.1 Identifier les biens à protéger

Notre serveur Web. Ports : 80 (HTTP), 443 (HTTPS)

## 3.2 Lister les vulnérabilités et menaces pesant sur ces biens

Voici les vulnérabilités et les menaces principales :
- Injections SQL
- Cross-Site Scripting (XSS)
- Déni de service.
Menaces principales : Vol de données, défacement de site web, ...

## 3.3 Evaluer les risques

| #   | Menace                                   | Probabilité | Impact | Estimation du Risque | Contre-Mesure                                    |
| --- | ---------------------------------------- | ----------- | ------ | -------------------- | ------------------------------------------------ |
| 1   | Injections SQL (Service Web)             | Moyenne     | Élevé  | Élevé                | Utilisation de pare-feu applicatif               |
| 2   | Cross-Site Scripting (XSS) (Service Web) | Faible      | Moyen  | Moyen                | Sécurisation des configurations des serveurs web |
| 3   | Déni de service (Service Web)            | Moyenne     | Moyen  | Moyen                | Surveillance et prévention des attaques DoS      |

## 3.4 Choisir et mettre en oeuvre des contre-mesures pour contrer les risques

-   Utilisation de pare-feu applicatif pour détecter et bloquer les injections SQL et les attaques XSS.
-   Sécurisation des configurations des serveurs web pour prévenir les attaques par déni de service.

## 3.5 Prévoir les risques résiduels et organiser la réaction en cas d’incident (détection, réaction et récupération)

-   Détection et Réaction aux Attaques Web : Installation de systèmes de détection d'intrusion pour surveiller en temps réel les attaques contre les services web. Des mécanismes de réaction automatique peuvent être mis en place pour bloquer les adresses IP malveillantes.
-   Plan de Restauration de Sites Web : Élaboration d'un plan détaillé pour restaurer les sites web en cas de compromission, y compris la restauration à partir de sauvegardes et la vérification de l'intégrité du code source.

# 4. Service Mail

# 5. Amélioration continue

## Veille Technologique :

-   Analyse des Tendances en Sécurité : Surveillance régulière des nouvelles tendances en matière de sécurité informatique, y compris les techniques d'attaque émergentes et les vulnérabilités récemment découvertes.
-   Évaluation des Solutions de Sécurité : Étude des nouvelles technologies et des solutions de sécurité pour déterminer leur pertinence pour l'infrastructure Docker, en tenant compte des besoins spécifiques de chaque service.

## Révision des Politiques et des Contre-Mesures :

-   Audits de Sécurité Réguliers : Réalisation périodique d'audits de sécurité pour évaluer l'efficacité des politiques et des contre-mesures en place, en identifiant les lacunes potentielles et en proposant des améliorations.
-   Formation et Sensibilisation : Sensibilisation continue des utilisateurs et du personnel technique aux bonnes pratiques en matière de sécurité, y compris la formation sur la gestion des mots de passe, la détection des attaques par phishing, et les procédures d'urgence en cas d'incident de sécurité.