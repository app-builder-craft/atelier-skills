# Le besoin et les défauts

## Compare le comportement au besoin

Pars du résultat attendu pour chaque personne et cite l'exigence concernée. Cherche les attentes oubliées, partielles ou mal réalisées, ainsi que les comportements ajoutés sans demande.

Lis les essais avant l'implémentation. Vérifie qu'ils observent un effet du contrat et qu'ils couvrent les valeurs limites, les refus, les échecs et les reprises qui comptent.

Suis les données et l'état de l'entrée au résultat stocké ou affiché. Pense aux valeurs absentes, vides ou extrêmes, aux doublons, à l'ordre des événements et aux accès simultanés.

Pour un correctif, cherche la preuve que l'essai échoue avant et réussit après pour la bonne raison.

Si un essai décisif semble pouvoir passer à tort, propose de le confronter à une faute volontaire ciblée, par exemple une condition inversée. Vérifie que la faute est bien présente dans la copie d'essai et que le contrôle la détecte.

## Vérifie que les contrôles résistent

Compare le contrat de qualité et ses contrôles aux deux révisions, y compris ce que le diff a retiré. Cherche cinq façons de rendre un échec invisible.

1. Un seuil devient plus facile à atteindre, un contrôle est retiré ou son échec cesse de bloquer.
2. Un essai est supprimé, ignoré ou lancé seul, ou une assertion disparaît d'un essai conservé.
3. Une instruction fait taire le linter, le typage, la couverture, la mutation ou le contrôle des secrets.
4. Une fonction laissée vide ou une erreur avalée cache un travail inachevé.
5. Une exception apparaît ou s'élargit sans décision. Cherche sa raison, son périmètre, son responsable et sa date de fin.

Lis le code qui interprète le résultat. Distingue un passage réel, une violation et une analyse impossible ou incomplète. Un rapport vide ou invalide, ou une commande qui échoue avant d'analyser, ne suffit jamais pour conclure.

Vérifie que la commande réelle réussit sur un témoin conforme, et qu'elle échoue aussi bien sur une violation connue que sur une panne de l'analyseur. Pour un seuil de gravité, vérifie aussi un constat en dessous du seuil.

## Quand les exigences de qualité restent à fixer

Si le projet cherche encore à fixer ses exigences, relève d'abord ce qui est déjà mesuré et où les contrôles tournent. Propose au propriétaire les dimensions utiles, leur coût et le moment où un échec doit bloquer. Sans cible approuvée, propose de mesurer l'existant puis de tenir ce niveau.

Associe chaque contrainte à une raison, une commande et un moment d'exécution. Garde les contrôles rapides près de l'édition et les plus coûteux pour la vérification ou l'intégration continue.

Un contrôle indépendant de la suite du projet apporte une preuve complémentaire.

## Contrôle les preuves annoncées

Vérifie quels essais, compilations et parcours manuels ont réellement tourné, et sur quelle révision. Pour un écran, une capture avant et après peut montrer l'écart, tandis que le parcours joué vérifie le comportement.

Privilégie une commande du projet qui termine sans interaction et produit un résultat stable, avec un statut exploitable. Si une commande sert à collecter la preuve, garde son statut et ses erreurs, et distingue une recherche sans résultat d'une panne d'exécution.
