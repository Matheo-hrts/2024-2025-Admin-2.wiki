# 1. Bug report<br>
Voici le lien vers notre issues pour la description du bug :<b>
https://github.com/Matheo-hrts/2024-2025-Admin-2/issues/1

# 2. Analyse du problème<br>

![image](https://github.com/user-attachments/assets/88d04a23-cfe9-4dab-bcfa-5630bd22b9a6)

Après avoir effectué une capture wireshark sur le vps, on constate une erreur à la ligne 12-13.


# 3. Explication du problème 
<br>
Le problème venait bien d'une mauvaise configuration du mail où le domaine students.ephec.be avait été ajouter dans le fichier de configuration de PostFix. Ce dernier traité le domaine en question comme un domaine local donc Postfix pense être responsable du domaine. Et lorsqu'il tente de livrer les mails localement les users de ce domaine n'existe pas sur le serveur. 

# 4. Correction du bug
Il va donc falloir retirer le domaine students.ephec.be de la config Postfix/vhost. Via ´´docker exec -it mailserver /bin/bash´´ et ´´nano /etc/postfix/vhost´´ nous allons pouvoir retirer manuellement le domaine.<br>
![image](https://github.com/user-attachments/assets/893588d5-c6d7-4f20-8dae-1442f65feb86)


# 5. Validation
## Procédure
Avec ´´docker exec -it mailserver /bin/bash´´ suivis de ´´nano /etc/postfix/vhost´´ on peut constater qu'il n'y plus le domaine dans postfix.<br>
![image](https://github.com/user-attachments/assets/81151773-fc73-4e28-ab68-71690478ea75)

Il n'y a plus d'erreur lorsqu'on fait une capture

![image](https://github.com/user-attachments/assets/6af8dc9c-c109-4163-be37-d546ad80902b)


## Vérification
Maintenant en envoyant un mail à students.ephec.be il arrive bien à destination.