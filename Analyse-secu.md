## Identifications des biens

1. Nos biens physiques sont les suivants: dans notre cas il n'y a qu'un seul serveur étant donné que tous les services sont hébergé sur un seul VPS, néanmoins il faut aussi prendre en compte les ordinateurs des personnes ayant accès au VPS lui même et surtout leur clé publique.

2. Pour les biens immatériels cela concerne les différents services/conteneurs: le DNS, le WEB, le PHP, MariaDB ainsi que le Mail. 

3. En ce qui concerne les biens logiques: il y a surtout les données contenus à l'intérieur de la database, mais aussi les comptes mails du domaine. 

## Vulnérabilités et menaces

Les vulnérabilités des biens physiques sont les suivantes:
- L'accès à la machines physiquement par une personne malintentionnée ce qui peut-être provoqué par le manque de précautions par le détenteur des accès.
- Les risques envirônementaux tels que les inondations, les tremblements de terres, les tempêtes, les incendies (OVH) etc...
- Les attaques logiciels tels que le DDoS qui a pour but de saturer un serveur pour que celui-ci n'arrive plus à répondre aux requêtes.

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
| 1  | Accès au machines physiques          | Moyennes    | Très fort | Très fort            | Instruire les personnes ayant accès au matériels des risques, chiffrer les données des ordinateur,...                             |
| 2  | Risques environementaux              | Faible      | Très fort      | Fort                 | Mises en places de copies, backup pour reconstruire et perdre le moins d'informations en cas de catastrophes.                     |
| 3  | DDos                                 | Elevé       | Moyen     | Moyen                | Mises en places de fail2ban et filtrage des ping et accès au site ou web.                                                         |
| 4  | Cache poisoning                      | Faible      | Moyen     | Faible               | Mises en places de DNSSEC.                                                                                                        |
| 5  | ID spoofing                          | Moyen       | Fort      | Moyen                | Mises en places de vérifications du serveur dns pour que le clients ne se retrouve pas sur les mauvais site web/autres.            |
| 6  | Tunneling DNS                        | Moyen       | Fort      | Fort                 | Mise en place d'un pare-feu bien configurer pour éviter que celui ci ne se fasse contourner plus mise en place d'un reverse proxy. |
| 7  | Injections SQL                       | Moyen       | Faible    | Moyen                | Utiliser des APIs qui ont des vérifications anti injections + des vérifications supplémentaires si nécessaire                      |
| 8  | Fuites de données                    | Faible      | Très fort | Fort                 | Vérifier régulièrement les systèmes de sécurité ainsi que les mettre a jours pour éviter les failles de sécurité.                |
| 9  | Mauvaises configurations de sécurité | Faible      | Très fort | Fort                 | Vérifier les installations de sécurité et régulièrement faire des mises à jours, si nécessaire programmer des bugs bounty.         |
| 10 | Problèmes de cryptographies          | Faible      | Fort      | Moyen                | Vérifier les signatures cryptographiques ainsi que les clés d'encryptions.                                                         |

Nous pouvons observer que les risques à surveiller en priorité sont: #1, #8 et #9.

## Contre-mesures

Les contres mesures à mettre en places principalement seront celles-ci:
1. Instruire les personnes ayant accès aux matériels des risques, chiffrer les données des ordinateur,...
  Ceci nécessite beaucoup de moyen mais est nécessaire car il s'agit d'un des plus gros risques étant donné que l'accès à du matériel physiques d'un détenant des droits haut placé rend possiblement tout le réseaux vulnérable/compromis.

8. Vérifier régulièrement les systèmes de sécurité ainsi que les mettre à jour pour éviter les failles de sécurité.
  Ceci ne nécessite pas nécessairement beaucoup de moyen ni de temps juste d'être rigoureux concernant les mises à jours ainsi que les tests de sécurité.

9. Vérifier les installations de sécurité et régulièrement faire des mises à jour, si nécessaire programmer des bugs bounty.
  Ceci est en partie couvert par le point 8 néanmoins la possibilité de bugs bounty reste intéressante bien que couteuse.

## Gestion des risques résiduels et procédures de détection/réaction/récupération

RTO:
  En ce qui concerne le temps consacrer à la procédure détection/réaction/récupérations ne devrais pas prendre plus d'une demi-journée de travail (4 heures) ceci sans compter le temps nécessaire par le serveur pour copier les données perdues.

RPO:
  Nous ne pouvons pas nous permettre de perdre des données qui n'ont pas été backup de plus de 24 heures. Après ce délais les données perdues seraient de plus en plus difficile à récupérer.

## Amélioration continue

Pour que les biens aussi bien physique que logique soit protéger, des vérifications rigoureuses et redondantes sont nécessaires pour éviter les plus possibles les différents problèmes qui pourraient être rencontrer ainsi que que les menaces 'day 0'.