# 1. Bug report<br>
Voici le lien vers notre issues pour la description du bug :<b>
https://github.com/Matheo-hrts/2024-2025-Admin-2/issues/1

# 2. Analyse du problème<br>

## Logs

![image](https://github.com/user-attachments/assets/be2bf96d-9c78-49d7-bfad-8c76dc0f378f)

Suite à l'analyse des logs, nous constatons que le mailserver cherche un utilisateur de son propre domaine à la place d'un domaine externe.


# 3. Explication du problème 
<br>
Le problème venait bien d'une mauvaise configuration du mail où le domaine students.ephec.be avait été ajouter dans le fichier de configuration de PostFix. Ce dernier traité le domaine en question comme un domaine local donc Postfix pense être responsable du domaine. Et lorsqu'il tente de livrer les mails localement les users de ce domaine n'existe pas sur le serveur. 

# 4. Correction du bug
Il va donc falloir retirer le domaine students.ephec.be de la config Postfix/vhost. Via `docker exec -it mailserver /bin/bash` et `nano /etc/postfix/vhost` nous allons pouvoir retirer manuellement le domaine.<br>
![image](https://github.com/user-attachments/assets/893588d5-c6d7-4f20-8dae-1442f65feb86)


# 5. Validation
## Procédure
Avec `docker exec -it mailserver /bin/bash` suivis de `nano /etc/postfix/vhost` on peut constater qu'il n'y plus le domaine dans postfix.<br>
![image](https://github.com/user-attachments/assets/81151773-fc73-4e28-ab68-71690478ea75)

Les logs n'affichent plus d'erreur :

![image](https://github.com/user-attachments/assets/75f9e7f2-c998-44e0-a8fe-f0254c90e0d5)

Nous pouvons observer que notre serveur mail se connecte avec l'entité `students.ephec.be`


## Vérification
Maintenant en envoyant un mail à students.ephec.be il arrive bien à destination.