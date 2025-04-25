# 1. Bug report<br>
Voici le lien vers notre issues pour la description du bug :<b>
https://github.com/Matheo-hrts/2024-2025-Admin-2/issues/1

# 2. Analyse du problème<br>

# 3. Explication du problème 
<br>
Le problème venait bien d'une mauvaise configuration du mail où le domaine students.ephec.be avait été ajouter dans le fichier de configuration de PostFix. Ce dernier traité le domaine en question comme un domaine local donc Postfix pense être responsable du domaine. Et lorsqu'il tente de livrer les mails localement les users de ce domaine n'existe pas sur le serveur. 

# 4. Correction du bug
# 5. Validation
## Procédure
## Vérification