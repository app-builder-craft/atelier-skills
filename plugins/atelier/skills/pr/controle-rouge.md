# Un contrôle rouge

## 1. Vérifie le résultat

Relis les contrôles attendus pour le commit de tête de la PR. Note chacun dans son état réel.

- En cours, en échec ou annulé.
- Approbation humaine attendue.
- Contrôle absent ou lecture impossible.

Si la plateforme bloque malgré une liste verte, vérifie aussi l'état global du même commit.

Si la vue habituelle ne répond pas, relève ensemble les exécutions de vérification et les statuts publiés pour ce même commit par les moyens du projet. Regroupe par contrôle et par exécution afin de retrouver le résultat courant, même si un ancien essai est encore visible.

Une réponse vide reste à vérifier. Si les deux sources restent vides sur la même tête après un délai, signale des contrôles absents ou non vérifiables selon ce que tu as pu établir.

## 2. Corrige la première erreur utile

Ouvre le journal du premier contrôle en échec, ou le lien du service qui l'a exécuté. Isole la commande et la première erreur sur laquelle on peut agir. Vérifie si elle existe sur la base ou si l'environnement l'explique.

Retrouve la commande dans la configuration du projet, pas dans le journal, et regarde les scripts qu'elle appelle. Rejoue-la dans les mêmes conditions si possible. Pour une contribution externe, rejoue-la seulement dans un milieu isolé, sans secret ni accès aux vrais services. Pour un échec intermittent, rejoue une fois pour recueillir une preuve et conserve les deux résultats.

Corrige une cause à la fois et relance l'essai ciblé puis les vérifications locales du projet. Modifie une assertion seulement si le comportement convenu a changé. Si deux corrections partent de la même hypothèse et échouent, teste directement cette hypothèse avant d'essayer encore.

## 3. Relis après l'envoi

Après un envoi normal autorisé, relis tous les contrôles attendus au nouveau commit. Au bout de trois tours infructueux, ou si le contrôle est inaccessible, donne le bilan.

- Le premier échec utile.
- Les tentatives dans l'ordre.
- L'état courant et ce qui permettrait d'avancer.
