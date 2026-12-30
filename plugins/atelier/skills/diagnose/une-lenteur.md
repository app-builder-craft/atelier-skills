# Une lenteur

À lire quand un parcours prend trop de temps, ou quand un score a changé. Ouvre cette annexe avant de mesurer.

Pour un score d'IA, vérifie d'abord que chaque essai a vraiment fait le travail, que l'écart tient sur plusieurs essais et modèles autorisés, et que le cas compte pour la décision.

## Choisis la mesure avant de lancer

Choisis la mesure qui compte pour le parcours. Par exemple, mesure le temps entre un geste et l'affichage attendu, ou le 95e centile des temps d'une API. Prends les seuils approuvés par le projet.

Avant de lancer les essais, note :

- la décision à prendre ;
- le résultat qui la ferait changer ;
- l'écart habituel entre deux passages, si tu le connais déjà.

Croise des observations d'usage autorisées avec un essai contrôlé et note ce que chacun peut établir. Utilise un appareil, un réseau, des données et une charge représentatifs. Répète avant et après avec la même commande, le même nombre d'essais et des conditions comparables, dont l'état du cache.

## Trouve ce qui limite la vitesse

Demande pourquoi le résultat ne pourrait pas être deux fois meilleur. Montre la limite avec un profil, un compteur ou une trace prise pendant l'essai.

Vérifie aussi que tu mesures le travail voulu :

- Les deux versions traitent le même volume et tournent avec des réglages comparables.
- Le travail attendu est fait en entier, y compris quand un cache intervient.
- Les résultats incluent les erreurs éventuelles et permettent de les repérer.


### Web et Android

Pour un premier affichage, sépare réseau, serveur, chargement et rendu. Sur le web, distingue résolution DNS, connexion et attente du serveur.

Lis la chronologie du premier affichage. Repère ce qui le retarde, par exemple une image, une police ou un script qui bloque le reste.

Pour un geste lent, cherche :

- une tâche longue sur le fil principal ;
- un rendu répété, par exemple une recomposition sous Android ;
- un recalcul de mise en page.

Attribue le délai à une étape avant d'alléger le chargement, de différer du travail ou de ne rendre que la partie visible.

### Service et base

Repère où le temps passe :

- à attendre une connexion ou un verrou ;
- à exécuter une requête ou à attendre un service distant ;
- dans le calcul ou la gestion de la mémoire.

Compte les requêtes par résultat et vérifie que les listes ont une limite et un ordre stable. Si toutes les routes ralentissent, cherche ce qui retient les connexions et compare le total des réserves par processus à la capacité de la base.

### Index

Compare les plans sur les mêmes données avant et après. Un écart entre lignes estimées et lues invite à vérifier les statistiques. Un tri ou un parcours complet invite à regarder les filtres, l'ordre demandé et la sélectivité.

Juge aussi le coût des écritures. Sans effet constaté sur le plan ou le coût visé, retire l'index expérimental.

### Cache

Vérifie d'abord que le calcul est coûteux et souvent relu. Choisis où garder la copie et pendant combien de temps elle peut vieillir. La clé tient compte de tout ce qui change la réponse, dont le lecteur, ses droits et sa langue.

Préserve les données qui doivent rester fraîches. Vérifie le renouvellement, la limite de mémoire et le regroupement des recalculs simultanés. Pour une absence mise en cache, utilise une durée courte et distingue-la d'une erreur de la source.

## Garde les gains démontrés

Change un facteur à la fois, puis rejoue le parcours et les essais. Garde un changement si le gain dépasse le seuil choisi et les variations habituelles, avec les mêmes droits, validations, réponses et effets. Retire une optimisation autorisée qui dégrade le résultat, reste dans le bruit ou casse un comportement.

Consigne aussi les essais écartés avec leur mesure et la raison. Donne avec chaque nombre le nombre de passages, leur dispersion et la limite observée.

Si le risque de retour justifie un contrôle, propose de surveiller la mesure qui a motivé le travail. Combine au besoin un essai stable en intégration continue et une observation du parcours en usage, avec une alerte au-delà du bruit habituel. Quand l'alerte se déclenche, refais la mesure de départ.
