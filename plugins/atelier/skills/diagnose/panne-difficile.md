# Une panne difficile

À lire si le défaut échappe aux essais, si une version fonctionnait, si une trace aiderait ou si deux tentatives échouent au même contrôle.

## Quand le défaut apparaît par moments

Si le défaut est intermittent, répète et donne le taux observé. Pour isoler ce qui change, compare :

- L'ordre des événements. Rejoue sous charge ou avec un délai contrôlé si deux opérations peuvent se croiser.
- L'environnement. Compare les versions, les réglages et les données.
- L'état partagé. Compare un passage isolé à un passage après d'autres opérations.

Si tu essaies sur une autre plateforme, dis jusqu'où l'analogie tient.

Indique « bloqué » si un moyen, un accès ou un état indispensable manque. Indique « non reproduit » si les essais ont pu tourner dans les conditions pertinentes sans montrer le défaut. Dans les deux cas, cite les essais faits et ce qui permettrait de reprendre.

## Quand une version fonctionnait

Dans une copie isolée, pars d'une version où l'essai réussit et d'une où il échoue. Essaie une version au milieu, puis garde la moitié qui contient la première panne. Garde le même essai disponible à chaque révision et marque à part celles qui ne peuvent être essayées.

## Quand il faut regarder ce qui se passe

Préfère un point d'arrêt ou une trace ciblée. Marque les traces temporaires d'un préfixe unique dans une copie d'essai autorisée. Cherche le préfixe pour vérifier le retrait des traces temporaires.

## Quand deux tentatives échouent au même contrôle

Après deux tentatives qui supposent la même chose et échouent au même contrôle, écris l'hypothèse commune. Cherche où les échecs se concentrent. Avant de réessayer, cherche une observation qui serait différente si l'hypothèse était fausse.

Attends un résultat qui permet de départager les causes avant de proposer un correctif.
