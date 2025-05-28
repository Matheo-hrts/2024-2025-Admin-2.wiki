## Schéma

![Sans-titre-2025-05-28-1519](https://github.com/user-attachments/assets/d28d5a10-ef12-458e-a7ac-e2cb6980b8db)


## Identifications des biens

1. Nos biens physiques sont les suivants, dans notre cas il n'y a qu'un seul serveur étant donné que tous les services sont hébergé sur un seul VPS. Néanmoins il faut aussi prendre en compte les ordinateurs des personnes ayant accès au VPS lui même et surtout leur clé publique.

2. Les biens immatériels concernent les différents services/conteneurs: le DNS, le WEB, le PHP, MariaDB ainsi que le Mail. 

3. En ce qui concerne les biens logiques, il y a surtout les données contenus à l'intérieur de la database, mais aussi les comptes mails du domaine. 

## Vulnérabilités et menaces

Les vulnérabilités des biens physiques sont les suivantes:
- L'accès à la machine physiquement par une personne malintentionnée. Ce qui peut être provoqué par le manque de précautions par le détenteur des accès.
- Les risques environnementaux tels que les inondations, les tremblements de terres, les tempêtes, les incendies (OVH) etc...
- Les attaques logiciels telles que les attaques par déni de service (DDoS) qui a pour but de saturer un serveur pour que celui-ci n'arrive plus à répondre aux requêtes.

Les vulnérabilités des biens immatériels sont les suivantes:
- Pour le DNS:
  - Le Cache poisoning.
  - Le ID spoofing.
  - Le tunneling DNS.
  - Le DDoS
- Pour le WEB/PHP/MariaDB:
  - Le DDoS.
  - Les injections SQL.
  - Les fuites de données.
  - Les mauvaises configurations de sécurité.
  - Un contrôle d'accès cassé/mal configuré.
  - Des problèmes de cryptographies.
- Pour le mail:
  - Les fuites de données.
  - Des problèmes de cryptographies.
  - Un accès non autorisé.

Pour ce qui concerne les biens logiques ils sont principalement:
- Les fuites de données.
- Les accès non autorisés.
- Les problèmes de cryptographies/hashage.

## Analyses des risques

| #  | Menace                               | Probabilité | Impact    | Estimation du risque | Contre-mesure                                                                                                                     |
|----|--------------------------------------|-------------|-----------|----------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| 1  | Accès aux machines physiques          | Moyennes    | Très fort | Très fort            | Instruire les personnes ayant accès au matériel des risques, chiffrer les données des ordinateurs,...                             |
| 2  | Risques environnementaux              | Faible      | Très fort      | Fort                 | Mises en places de copies, backup pour reconstruire et perdre le moins d'informations en cas de catastrophes.                     |
| 3  | DDoS                                 | Elevé       | Moyen     | Moyen                | Mise en place de fail2ban et filtrage des ping et accès au site ou web.                                                         |
| 4  | Cache poisoning                      | Faible      | Moyen     | Faible               | Mise en place de DNSSEC.                                                                                                        |
| 5  | ID spoofing                          | Moyen       | Fort      | Moyen                | Mises en places de vérifications du serveur dns pour que le client ne se retrouve pas sur les mauvais sites web/autres.            |
| 6  | Tunneling DNS                        | Moyen       | Fort      | Fort                 | Mise en place d'un pare-feu bien configurer pour éviter que celui-ci ne se fasse contourner plus mise en place d'un reverse proxy. |
| 7  | Injections SQL                       | Moyen       | Faible    | Moyen                | Utiliser des APIs qui ont des vérifications anti injections et éventuellement des vérifications supplémentaires si nécessaire                      |
| 8  | Fuites de données                    | Faible      | Très fort | Fort                 | Vérifier régulièrement les systèmes de sécurité ainsi que les mettre à jour pour éviter les failles de sécurité.                |
| 9  | Mauvaises configurations de sécurité | Faible      | Très fort | Fort                 | Vérifier les installations de sécurité et régulièrement faire des mises à jour. Si nécessaire programmer des bugs bounty.         |
| 10 | Problèmes de cryptographies          | Faible      | Fort      | Moyen                | Vérifier les signatures cryptographiques ainsi que les clés d'encryptions.                                                         |

Nous pouvons observer que les risques à surveiller en priorité sont: #1, #8 et #9.

## Contre-mesures

Les contre-mesures à mettre en places principalement seront celles-ci:
1. Instruire les personnes ayant accès au matériel des risques, chiffrer les données des ordinateurs,...
  Ceci nécessite beaucoup de moyens mais est nécessaire car il s'agit d'un des plus gros risques étant donné que l'accès à du matériel physique d'un détenant des droits haut placé rend possiblement tout le réseau vulnérable/compromis.

2. La protection du DNS via, l'interdiction de la récursion, l'interdiction de la mise en cache, un accès ouvert mais contrôlé :``recursion no; allow-query-cache { none; };`` et avec le DNSSEC. Le DNSSEC permet de garantir l’authenticité et l’intégrité des enregistrements DNS grâce à des signatures cryptographiques. Chaque réponse DNS est accompagnée d’une signature (RRSIG), vérifiable par les clients via une clé publique publiée dans le DNS. Cela empêche les attaques de type DNS spoofing ou cache poisoning, en assurant que les données DNS proviennent bien de la source légitime et qu’elles n’ont pas été altérées.

3. Travailler sous un utilisateur non privilégié plutôt que root pour renforcer la sécurité et la traçabilité.

4. Isoler dans des conteneurs Docker distincts (web, PHP, DB) limite les risques en cas de compromission. 

5. La gestion des logs via stdout et stderr permet de garder un oeil, de localiser et résoudre de possibles failles de sécurités.

6. Isoler la db pour pas quelle ne soit dans le même résaux que les autres serveurs. Et s'assurer de la sauvegarde de cette dernière. La mise en place de sauvegardes régulières de la base de données est essentielle pour prévenir la perte de données en cas d’incident. Dans notre infrastructure Docker, cela passe par l’utilisation de volumes pour garantir la persistance, et l’export des données.

8. Vérifier régulièrement les systèmes de sécurité ainsi que les mettre à jour pour éviter les failles de sécurité.
  Ceci ne nécessite pas nécessairement beaucoup de moyens ni de temps. Juste d'être rigoureux concernant les mises à jour ainsi que les tests de sécurité.

9. Vérifier les installations de sécurité et régulièrement faire des mises à jour, si nécessaire programmer des bugs bounty.
  Ceci est en partie couvert par le point 8, néanmoins la possibilité de bugs bounty reste intéressante bien que coûteuse.

## Gestion des risques résiduels et procédures de détection/réaction/récupération

RTO:
  En ce qui concerne le temps consacré à la procédure détection/réaction/récupération ne devrait pas prendre plus d'une demi-journée de travail (4 heures) ceci sans compter le temps nécessaire par le serveur pour copier les données perdues.

RPO:
  Nous ne pouvons pas nous permettre de perdre des données qui n'ont pas été backup de plus de 24 heures. Après ce délai, les données perdues seraient de plus en plus difficiles à récupérer.

## Amélioration continue

Pour que les biens aussi bien physiques que logiques soient protégés, des vérifications rigoureuses et redondantes sont nécessaires pour éviter le plus possibles les différents problèmes qui pourraient être rencontrés ainsi que les menaces 'day 0'.