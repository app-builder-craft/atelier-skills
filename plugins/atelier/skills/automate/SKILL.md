---
name: automate
description: Décrire une routine fiable et ses reprises humaines. À employer pour concevoir l’automatisation d’une tâche répétée ou d’une chaîne de travail.
---

# Concevoir une routine

Lis d'abord les [règles communes](../../REGLES.md) : elles l'emportent.

Décris une tâche répétée assez clairement pour qu'une autre personne puisse l'automatiser.
Le propriétaire doit pouvoir vérifier quand elle démarre, ce qu'elle fait et quand il reprend la main.

Si plusieurs tâches se relancent ou s'il faut choisir un service, lis [chaine.md](chaine.md).

## 1. Pars d'un cas réel

Pars d'un cas récent. Demande un exemple au propriétaire si aucun n'est disponible. S'il cherche quoi déléguer, parcours ses répétitions de la semaine et choisis avec lui une activité qui lui coûte du temps.

Cherche les outils et les conventions déjà en place.

Commence par la plus petite version qui rend service. Une commande suffit si la règle est stable. Garde une étape manuelle ou un agent quand le résultat exige un jugement.

## 2. Écris la procédure

Décris une procédure par routine à l'endroit prévu par le projet. Pose ensemble les questions indépendantes, avec une réponse recommandée pour chacune.

Choisis ce qui lance une exécution.

- Un événement quand il indique que le travail est dû.
- Un horaire quand la tâche dépend du temps.
- Un départ manuel quand quelqu'un choisit le moment.

Pour chaque exécution, écris les entrées, ce qu'elle peut lire ou écrire, la preuve de fin et ce qui démarre ensuite. Le lecteur doit pouvoir distinguer un succès, un échec et une tâche déjà faite.

## 3. Prévois les doublons et les reprises

Pour chaque entrée, y compris une source de tickets, définis la clé qui reconnaît une répétition. Précise comment une seule exécution prend la tâche. Indique où une reprise retrouve le résultat d'une écriture déjà faite.

Par exemple, un formulaire envoie deux fois le signalement 42. Les deux messages gardent le même identifiant. La routine retrouve le premier ticket et rend son lien.

Décris les résultats attendus pour ces essais.

- La tâche réussit une fois et rend sa preuve.
- Le même événement arrive deux fois.
- L'exécution reprend après une interruption qui a suivi une écriture.
- Un événement produit par la routine elle-même arrive en retour.
- La limite d'essais est atteinte et la routine s'arrête.

Filtre les événements de retour qui relanceraient toujours le même travail. Fixe un plafond d'essais et le destinataire du blocage.

## 4. Prépare la décision humaine

Quand une personne doit décider, prépare tout ce qui peut l'être dans le mandat. Donne-lui la décision attendue, ta recommandation, les preuves et le lien vers le résultat. Si un choix d'usage bloque, présente-le dès ce point.

Commence par un seul déclencheur, peu fréquent ou limité à une petite part des cas. Fixe avec le propriétaire les preuves qui permettront de l'élargir et le geste qui l'arrête. Lance une exécution réelle seulement si elle fait partie du mandat.

## C'est fini quand

- La procédure indique le départ, les écritures permises et le résultat attendu.
- Les essais couvrent un doublon, une interruption et un arrêt.
- Le propriétaire a le lien du document à valider. Il sait quelle décision lui revient et comment suspendre la routine.
