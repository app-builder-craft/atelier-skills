# Faire le point ou suivre une PR

Pour une demande d'état, relève une fois les commentaires et les contrôles au commit courant. Rends le bilan en lecture seule. Pour un suivi, continue dans les limites du travail demandé.

## 1. Lis les retours

Lis ensemble les commentaires sur les lignes du diff et la discussion générale. Classe-les par gravité et par action, puis donne les questions ouvertes. Vérifie chaque remarque sur le code courant, y compris celles des robots.

- Corrige les demandes fondées et mécaniques si le mandat le permet.
- Pour un faux positif, prépare la preuve qui l'écarte.
- Soumets les demandes ambiguës ou qui touchent aux droits, aux données ou à un risque grave au propriétaire.

Quand tu réponds à un retour corrigé, cite le commit qui le règle. S'il y a un conflit, suis [conflit.md](conflit.md) avant le reste. Si un contrôle échoue ou reste inconnu, ouvre [controle-rouge.md](controle-rouge.md).

## 2. Adapte l'attente

- Attends la fin des contrôles en cours ou relis leur état toutes les quelques minutes.
- Espace les points à 20 ou 30 minutes pendant l'attente d'une relecture.
- Une heure peut suffire pour repérer de nouveaux commentaires quand la PR est inactive.

Quand une autre PR vient d'être fusionnée, regarde si celle-ci doit être mise à jour avant de dire qu'elle attend une personne. Après un envoi autorisé, reprends les vérifications au nouveau commit et fais relire le changement. Borne à trois tours de correction et arrête la boucle dès qu'une décision humaine bloque la suite.

## 3. Rends l'état

Pour un suivi, présente une PR prête à la décision humaine quand les contrôles exigés passent, la relecture couvre le changement courant et les conflits et retours bloquants sont réglés. À la limite convenue, indique le blocage et la prochaine action. Si le suivi va jusqu'à la décision, distingue la mise en file de la fusion constatée.

Donne le lien, le commit courant et ce bilan.

- Les corrections, avec leur commit.
- Les retours réglés.
- Les points ouverts, avec leur raison.
