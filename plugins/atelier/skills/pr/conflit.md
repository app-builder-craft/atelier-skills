# Un conflit

## 1. Trouve les fichiers en conflit

Confirme la branche de base et son commit. Dans une copie isolée, inventorie tous les fichiers en conflit avec l'état Git et cherche les marqueurs dans le contenu. Si le rapprochement exige une réécriture de branche publiée, rends la branche et l'obstacle au propriétaire.

## 2. Garde les intentions compatibles

Lis l'intention des deux côtés. Garde les deux changements quand ils restent compatibles. Si une variante seule respecte le comportement convenu, retiens-la et explique la preuve.

Si le choix change l'usage ou reste ambigu, soumets les variantes au propriétaire. Limite tes retouches aux conflits. Si la base a changé autour du diff, vérifie les appels et dépendances qu'elle a pu modifier.

Régénère les fichiers de verrouillage avec le gestionnaire du projet.

## 3. Vérifie et rends l'état local

- Vérifie chaque fichier, les marqueurs restants et le diff final.
- Lance la compilation, les vérifications de style et les essais concernés prévus par le projet.
- Prépare localement les fichiers résolus selon l'état de la copie.

Rends les fichiers, les choix et les résultats. Le propriétaire reprend la suite depuis cet état local.
