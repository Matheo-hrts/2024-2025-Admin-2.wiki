## Schéma

![image](https://github.com/user-attachments/assets/04dd167e-6e98-4a1a-aa6d-31466895b943)

Dans le schéma ci-dessus est présenté un diagramme de la structure des services dans notre VPS fourni par OVH.
Le VPS possède le pare-feu physique d’OVH ainsi qu’un pare-feu logiciel géré avec UFW.
Nos différents services sont les suivants:
- Le DNS, qui a pour but de permettre aux différents clients/employés/autres de pouvoir accéder à notre VPS par le biais de son nom de domaine, pour cela il faut que le port 53 soit exposé aussi bien en TCP qu’en UDP.
- Le Web, qui a pour but de fournir un site web relié à une base de données (MariaDB) par le biais de PHP. Nous isolons la base de données dans un réseau avec comme seul communiquant le service PHP qui lui peut ensuite relayer les informations aux services nginx. Il faut donc que nginx soit accessible depuis l’extérieur en ouvrant les ports 80 et 443 pour HTTP et HTTPS respectivement, toutefois une connexion sur le port 80 sera redirigée sur le port 443 afin d’utiliser la norme HTTPS.
- Le mail, qui a pour but de fournir des adresses mails et gérer ces dits mails pour les employés, il faut donc que les ports SMTP (25), ESMTP (465 et 587) et IMAP (143 et 993) soient ouverts, tous avec TLS implicite et explicite.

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
  - Le cache poisoning: Le principe consiste à envoyer des informations falsifiées au résolveur.
  - L'ID spoofing: C'est l'usurpation d'identité d'un DNS pour faire croire au client que nous sommes le DNS légitime et rediriger vers des IPs malveillantes.
  - Le tunneling DNS: Utiliser les messages DNS pour passer à travers les mesures de sécurité.
  - Le DDoS: Envoyer un nombre important de requêtes afin de mettre hors service le DNS.
- Pour le WEB/PHP/MariaDB:
  - Le DDoS: Envoyer un nombre important de requêtes afin de mettre hors service le service Web.
  - Les injections SQL: Un attaquant injecte du code malveillant par le biais d’une requête SQL.
  - Les mauvaises configurations de sécurité: Ne pas changer la configuration par défaut, ne pas mettre de mot de passe ou laisser ceux par défaut.
  - Un contrôle d'accès mal configuré: Un contrôle d'accès mal configuré peut donner des accès à des données sensibles à des personnes non autorisées.
  - Des problèmes de cryptographie: Les données sensibles ne sont pas correctement protégées, ce qui mène à la compromission de données sensibles.
- Pour le mail:
  - Interceptions et modifications d'un mail : Intercepter un mail et modifier son contenu avant de le rediriger vers le destinataire.
  - DDoS: Envoyer un nombre important de requêtes afin de mettre hors service le service Mail.
  - L'ID spoofing: C'est l'usurpation d'identité d'un Mail pour faire croire au client que nous sommes le Mail légitime et envoyer des mails de spams ou de phishing.
  - Mauvaise configuration: Une mauvaise configuration du service mail peut entraîner un blacklisting de la part des autres serveurs mail.

## Analyses des risques

| #  | Menace                               |Explication de la menace | Probabilité | Impact    | Estimation du risque | Contre-mesure                                                                                                                     |
|----|--------------------------------------|------------------------------|-------------|-----------|----------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| 1  | Accès physique non autorisé aux machines |Une personne non autorisée pourrait accéder physiquement à des serveurs ou ordinateurs contenant des données sensibles.| Faible    | Très élevé | Élevé            | Instruire les personnes ayant accès au matériel des risques, chiffrer les données des ordinateurs,...                             |
| 2  | Risques environnementaux              |Par exemple, incendie, inondation, panne électrique majeure. Ces événements peuvent endommager ou détruire le matériel et les données en frappant des endroits qui hébergeraient nos données.| Faible      | Très élevé      | Élevé                 | Mises en places de copies, backup pour reconstruire et perdre le moins d'informations en cas de catastrophes.                     |
| 3  | DDoS                                 |Un attaquant tente de rendre un site ou service indisponible en le surchargeant de requêtes.| Elevé       | Élevé     | Élevé                | Mise en place de fail2ban et filtrage des ping et accès au site ou web.                                                         |
| 4  | Cache poisoning                      |Un attaquant modifie des entrées DNS mises en cache pour rediriger les utilisateurs vers un site malveillant.| Faible      | Moyen     | Faible               | Mise en place de DNSSEC.                                                                                                        |
| 5  | ID spoofing                          |Un attaquant se fait passer pour une autre machine pour intercepter ou rediriger des communications.| Moyen       | Élevé      | Moyen                | Mises en places de vérifications du serveur dns pour que le client ne se retrouve pas sur les mauvais sites web/autres.            |
| 6  | Tunneling DNS                        |Une technique qui consiste à faire passer du trafic interdit via des requêtes DNS.| Moyen       | Élevé      | Élevé                 | Mise en place d'un pare-feu bien configurer pour éviter que celui-ci ne se fasse contourner plus mise en place d'un reverse proxy. |
| 7  | Injections SQL                      |Un attaquant envoie des requêtes malveillantes dans des champs de formulaire pour exécuter du code SQL arbitraire.| Moyen       | Faible    | Moyen                | Utiliser des APIs qui ont des vérifications anti injections et éventuellement des vérifications supplémentaires si nécessaire                      |
| 8  | Fuites de données                   |Des données peuvent être exposées à des personnes non autorisées (par erreur, piratage ou mauvaise configuration).| Faible      | Très Élevé | Élevé                 | Vérifier régulièrement les systèmes de sécurité ainsi que les mettre à jour pour éviter les failles de sécurité.                |
| 9  | Mauvaises configurations de sécurité |Une mauvaise configuration peut ouvrir la porte à des intrusions par un port ouvert ou un accès admin non protégé.| Faible      | Très élevé | Élevé                 | Vérifier les installations de sécurité et régulièrement faire des mises à jour. Si nécessaire programmer des bugs bounty.         |
| 10 | Problèmes de cryptographies          |L’usage de protocoles ou de clés obsolètes ou mal configurées peut compromettre la confidentialité et l’authenticité des données. Le risque est donc modéré.| Faible      | Élevé      | Moyen                | Vérifier les signatures cryptographiques ainsi que les clés d'encryptions.      

| Services | Risque identifié | Description | Probabilité | Impact    | Estimation du risque | Contre-mesures | Validation |
|-----------|---------------------------|--------------------------|-----------------|----------------|-------------------------|-----------------------------|------------------------|
| Web | Vols de données non chiffrées | Lors de l'échange entre un service web et un utilisateur, les informations sont visibles en texte clair. Un attaquant peut intercepter et exploiter ces données. | Très élevé | Très élevé | Très élevé| Mettre en place HTTPS pour chiffrer les échanges et améliorer la confidentialité. |  Aller sur la page web et vérifier que le site est disponible en https (petit cadenas)|
| Web | Exploitation de ports ou services dépréciés | Un service ou port ancien toujours actif peut être une porte d’entrée pour un attaquant dans l’infrastructure. | Elevé | Elevé | Elevé | Appliquer les bonnes pratiques de *hardening* : fermer les ports inutilisés, arrêter les services non essentiels, effectuer des mises à jour régulières du VPS et des images des services. Configuration correcte du firewall.|Faire régulièrement des dockers ps ainsi que vérifier les ports ouverts par un service et les comparer aux ports nécessaires.|
| Mail | Spams et phishing | Spam: aussi appelé pourriel est principalement des publicités envoyées en grande quantité. Phishing: Un attaquant envoie un mail provenant d'une adresse semblant à première vue fiable mais contenant un lien ou un fichier malicieux. Ce type de mail joue souvent sur un caractère urgent à propos de son contenu. | Très élevé | Modéré | Modéré| Mettre en place DKIM, DMARC, SpamAssassin, SPF, record MX PTR-A ainsi un firewall correct. Et sensibiliser les employés à ce type de menaces. | Utiliser MXToolBox ainsi que DKIMValidator et SpamAssassin. |
| Mail | Menaces sur la confidentialité | Un mail peut contenir des données professionnelles confidentielles ou bien des données privées sensibles qui ne doivent pas tombé entre de mauvaises mains. | Elevé | Très élevé | Elevé| Mettre en place le chiffrement de communications protocolaire avec TLS.| Utiliser une trace wireshark et vérifier que l'échange est effectuer via TLS. |
| DNS | ID Spoofing, Cache Poisoning, Tunneling | Un attaquant exploite le DNS de divers manières pour attaquer soit les utilisateurs (ID Spoofing, Cache Poisoning) ou le réseaux (Tunneling) | Modéré | Elevé | Modéré| Mettre en place DNSSEC. | Utiliser zone master pour vérifier que DNSSEC est mit en place et fonctionnel. |





Nous pouvons observer que les risques à surveiller en priorité sont: #3, #8 et #9.


## Contre-mesures

- Firewall: Mise en place d’un pare-feu logiciel (UFW) en plus de celui matériel afin de limiter les ports ouverts.

- SSH: 
  - Changer le port par défaut de SSH (22) pour un autre plus aléatoire et robuste.
  - Instaurer l’obligation de s’authentifier avec une clé SSH (donc aussi désactiver le login par mot de passe).
  - Désactiver le login du compte superutilisateur.

- Mise à jour fréquente: Mettre à jour régulièrement le VPS ainsi que les différents services et conteneurs.

- Limiter les droits: Nous limitons les droits octroyés à chacun des employés au strict minimum pour pouvoir mener à bien son travail, mais personne ne doit avoir de droits octroyés sans raison valable.

- Backups: Nous prenons soin de faire des backups de manière régulière (toutes les 4 heures) en suivant la règle des 3-2-1 (avoir au minimum 3 copies des données, sur au moins 2 machines physiques différentes et au moins une dans une autre position géographique).

- Fail2Ban: Instaurer Fail2Ban, un service permettant de limiter les intrusions par brute force en bannissant les IPs ayant échoué à s’authentifier à plusieurs reprises.

- DNSSEC: Nous avons instauré les DNSSEC sur notre service DNS (Bind9) pour pouvoir certifier la validité des ressources provenant de nos Resource Records. La zone parente a elle aussi enregistré un DS, ce qui permet de déléguer son autorité sur notre serveur.

- DKIM: Nos mails possèdent une signature DKIM qui permet d’authentifier le serveur d’où le mail provient. Elle permet au destinataire de confirmer l’identité de l’expéditeur pour limiter les risques de phishing ou de spams.

- DMARC: Une politique DMARC a été mise en place, permettant plusieurs actions quant à la gestion des spams (par exemple, la mise en quarantaine).

- SPF: Un Resource Record de type TXT dans la zone DNS permet de signaler au monde quels serveurs mail sont autorisés à envoyer des mails.

- TLS: Nous créons un certificat TLS avec Let’s Encrypt pour les services web et mail. L’utilisation de TLS permet de sécuriser les mails ainsi que les services web.

- SpamAssassin: Instaurer SpamAssassin, un service qui permet de détecter les spams entrants de manière efficace. Il permet de filtrer les spams sur notre service mail.

- Docker Network: Pour isoler nos différents services et limiter les risques, nous utilisons des networks Docker pour nos services, comme nous pouvons le voir, par exemple, entre nginx et PHP ainsi qu’entre PHP et MariaDB dans le diagramme plus haut.

- Docker Swarm: Afin de limiter les dégâts d’une attaque DDoS, la mise en place de Swarm permet une haute disponibilité de nos services.

- Confidentialité: Nous prenons soin de ne pas divulguer d’informations sensibles telles que mots de passe, noms d’utilisateurs ou autres, malgré le fait que notre code soit présent sur GitHub ou Docker Hub. Les données sensibles doivent être mises soit dans des `.secrets`, soit dans des `.env`.

- Suivi des dernières nouveautés en ce qui concerne les failles de sécurité: Garder un œil et être au courant des dernières failles de sécurité est très important pour la sécurisation de nos services et nous permet d’agir de manière préventive.

- Avoir plusieurs hébergeurs ou au moins plusieurs positions géographiques: Avoir soit plusieurs hébergeurs, soit choisir plusieurs positions géographiques pour nos serveurs permet, en cas de catastrophe (ex. incendie d’OVH en 2021), que l’impact soit moins important de notre côté.


## Gestion des risques résiduels et procédures de détection/réaction/récupération
- Gestion des risques résiduels :  
  Nous traitons déjà en grande partie les risques cités, malgré cela certains restent présents :

  - Accès aux machines physiques : Étant donné la nature de la présentation de notre infrastructure, nous ne pouvons pas gérer directement l'accès physique des machines. Pour cela, nous sommes contraints de faire confiance à la sécurisation d'OVH, qui est très certainement excellente. Toutefois, cela reste un point que nous ne pouvons pas gérer nous-mêmes.

  - DDoS : Un risque d'attaque par déni de service reste toujours très présent malgré les contre-mesures déjà mises en place. Si un attaquant venait à chercher profondément, celui-ci trouverait probablement un moyen de mettre hors service nos services avec une attaque DDoS. Si cela venait à se produire, nous couperions l'accès externe au service, préviendrions les clients de la situation et réglerions la situation le plus vite possible.

  - Incidents climatiques : Les risques liés aux incidents environnementaux, bien que faibles, restent présents et il est compliqué de les résoudre. Toutefois, comme cité plus bas, dans le futur nous souhaiterions avoir des infrastructures présentes sur plusieurs positions géographiques afin de limiter les risques climatiques.


- RTO (Recovery Time Objective):

  En ce qui concerne le temps de récupération acceptable, le maximum serait de 6 heures. Une interruption plus longue pourrait mener à de grosses pertes financières, que ce soit à cause de l’interruption du site web ou de l’interruption des services nécessaires au bon fonctionnement de l’entreprise (DNS pour l’accessibilité aux serveurs par leur nom de domaine, ainsi que les mails qui concernent bon nombre de communications de la part de l’entreprise, en interne ou en externe). Pour détecter et agir en cas de désastre, plusieurs administrateurs, à tour de rôle, surveilleront l’intégrité de l’infrastructure afin d’agir en tout temps.


- RPO (Recovery Point Objective):

  Nous accepterons de perdre tout au plus 4 heures de données, car étant donné nos préventions en ce qui concerne les backups (règle des 3-2-1), nous ne devrions jamais perdre un trop grand nombre de données en une seule fois. De plus, plus nous perdons un grand nombre de données, plus nos clients perdront confiance en nous ainsi qu’en notre professionnalisme, ce qui pourrait coûter cher tant d’un point de vue financier que réputationnel.


## Amélioration continue

Les mesures de sécurité intégrées actuellement sont suffisantes pour l'infrastructure actuelle de l'entreprise. Toutefois, des vérifications rigoureuses sur les logs SSH du VPS, les accès à la base de données, etc., ainsi que des mises à jour régulières concernant le VPS lui-même ainsi que les conteneurs faisant tourner les différents services restent une priorité pour éviter les menaces à l'avenir. 

Nous comptons engager des experts en sécurité pour vérifier qu'il n'y ait pas de risque de failles ajoutées ou créées suite à l'ajout/modification de code, ainsi que pour porter un œil attentif sur notre infrastructure et nous conseiller sur des moyens de la renforcer encore davantage. 

Dans le futur, nous souhaitons aussi sensibiliser tous les employés à la cybersécurité pour limiter les attaques, par exemple de phishing. Nous souhaiterions aussi diversifier notre implantation géographique pour limiter les risques induits par les catastrophes naturelles ou incidents chez notre hébergeur. Pour finir, une implémentation d'une interface de monitoring aurait un bienfait non négligeable pour la détection d'activités anormales sur l'infrastructure.

## IA
ChatGPT a été utilisé pour corriger les fautes d'orthographes
