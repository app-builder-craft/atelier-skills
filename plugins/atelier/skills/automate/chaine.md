# Relier plusieurs tâches

## 1. Nomme les services

Réutilise les services qui remplissent déjà les rôles utiles.

- Ce qui reçoit les demandes et ce qui les suit.
- Là où vivent les branches et les PR.
- Ce qui lance les tâches et où elles tournent.
- Là où lire l'état, les journaux et les raisons d'arrêt.

Les journaux de la chaîne peuvent suffire au début. Pour un service manquant, vérifie avec quelle identité il émet ses événements et quelles actions ses droits permettent. Compare ses limites de durée, de débit, de concurrence, de rétention et de coût au travail prévu.

## 2. Fais reprendre au bon moment

Dans une chaîne automatisée, termine l'exécution à l'attente et reprends avec un nouvel événement après la réponse. Fais démarrer chaque exécution dans un espace neuf et garde son état et ses preuves dans un registre durable.

Une panne de la routine de réparation s'arrête avec son journal. Un nouveau contrôle peut s'étendre à un fichier par jour et s'arrêter quand la liste d'exceptions est vide.

## 3. Garde les relectures

Pour du code, prévois trois passages.

- Les contrôles du projet.
- Une relecture du diff dans une exécution distincte.
- La remise de la PR à la personne qui relit et fusionne.

Par exemple, un ticket validé lance une réalisation, puis une revue. Un retour fondé déclenche une correction bornée. Quand les contrôles passent et que les retours sont réglés, la PR attend la décision de la personne.
