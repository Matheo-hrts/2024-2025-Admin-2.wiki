## Identifications des biens

1. Nos biens physique sont les suivant: dans notre cas il n'y a qu'un seul serveur étant donné que tout les services sont tous héberger sur un seul VPS, néanmoins il faut aussi prendre en compte les ordinateur des personnes ayant accès au VPS lui même et surtout leur clé publique.

2. En ce qui concerne les bien immatériels cela concerne les différents services/conteneurs: le DNS, le WEB, le PHP, MariaDB ainsi que le Mail. 

3. En ce qui concerne les bien logiques: il y a surtout les données contenue a l'intérieur de la database, mais aussi les comptes mails du domaine. 

## Vulnérabilités et menaces

Les vulnérabilité des biens physique sont les suivant:
- L'accès a la machines physiquement par une personnes malintentionné ceci peut-être provoqué par le manque de précautions d'un détenant des accès.
- Les risques environementaux tels que les inoundations, les tremblements de terres, les tempêtes, les incendies (OVH) etc...
- Les attaques logiciels tels que le DDoS qui a pour but de saturer un serveur pour que celui-ci n'arrive plus a répondre au requètes.

Les vulérabilité des biens immatériels sont les suivants:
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
  - Un controle d'accès cassé/mal configuré.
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
| 5  | ID spoofing                          | Moyen       | Fort      | Moyen                | Mises en places de vérifications du serveur dns pour que le cliens ne se retrouve pas sur les mauvais site web/autres.            |
| 6  | Tunneling DNS                        | Moyen       | Fort      | Fort                 | Mise en place d'un parefeu bien configurer pour éviter que celui ci ne se fasse contourner plus mise en place d'un reverse proxy. |
| 7  | Injections SQL                       | Moyen       | Faible    | Moyen                | Utiliser des APIs qui ont des vérifications anti injections + des vérifications suplémentaires si nécéssaire                      |
| 8  | Fuites de données                    | Faible      | Très fort | Fort                 | Vérifier régulièrement les systèmes de sécurité ainsi que les mettres a jours pour éviter les failles de sécurité.                |
| 9  | Mauvaises configurations de sécurité | Faible      | Très fort | Fort                 | Vérifier les instalations de sécurité et régulièrement faire des mises a jours, si nécéssaire programmer des bugs bounty.         |
| 10 | Problèmes de cryptographies          | Faible      | Fort      | Moyen                | Vérifier les signatures cryptographiques ansi que les clés d'encryptions.                                                         |

Nous pouvons observer que les risques a surveiller en priorité sont: #1, #8 et #9.

## Contre-mesures

Les contres mesures a mettre en places principalement seront celles-ci:
1. Instruire les personnes ayant accès au matériels des risques, chiffrer les données des ordinateur,...
  Ceci nécéssite beaucoup de moyen mais est nécéssaires car il sagit d'un des plus gros risques étant donné que l'accès a du matériel physiques d'un détenant des droit au placé rend possiblement tout le réseaux vulnérable/compromis.

8. Vérifier régulièrement les systèmes de sécurité ainsi que les mettres a jours pour éviter les failles de sécurité.
  Ceci ne nécéssite pas nécéssairement beaucoup de moyen ni de temps juste d'être riquoureux concernant les mises a jours ainsi que les test de sécurité.

9. Vérifier les instalations de sécurité et régulièrement faire des mises a jours, si nécéssaire programmer des bugs bounty.
  Ceci est en partie couvert par le point 8 néanmoins la possibilité de bugs bounty restes intéressantes bien que couteuse.

## Gestion des risques résiduels et procédures de détection/réaction/récupération

RTO:
  En ce qui concerne le temps concacrer a la procédure détection/réaction/récupérations ne devrais pas prendre plus d'une demi-journée de travaille (4 heures) ceci sans compter le temps nécéssaire par le serveur pour copier les données perdues.

RPO:
  Nous ne pouvons pas nous permettre des données non backup de plus de 24 heures. Après ce délais les données perdue serait de plus en plus difficile a récuperer.

## Amélioration continue

Pour que les biens aussi bien physique que logique soit proteger, des vérifications rigoureuses et redondantes sont nécéssaires pour éviter les plus possibles les différents problèmes qui pourrais êtres rencontrer ainsi que que les menaces 'day 0'.