# Préparer un changement, plusieurs fonctions ou une migration

Ouvre la partie qui correspond au travail.

## Faire évoluer une fonction déjà livrée

Crée une fiche qui renvoie au besoin en vigueur. Décris ce que la fonction fait aujourd'hui, ce qu'elle doit faire après le changement et ce qui doit rester vrai. Garde la trace des idées reportées et de leur raison.

Après livraison, reporte le résultat dans le besoin de référence et marque la fiche réalisée.

## Organiser plusieurs fonctions

Fais approuver une carte courte des fonctions avant de les détailler. Donne à chaque fonction un identifiant stable, sa responsabilité, ses dépendances et son ordre de réalisation.

Vérifie que les dépendances ne bouclent pas. Rattache les plans et les tâches aux identifiants. Décris chaque contrat partagé du côté de la fonction qui le fournit.

## Migrer beaucoup d'appelants

1. Ajoute la nouvelle forme à côté de l'ancienne.
2. Fais passer les appelants par petits lots et vérifie chaque lot.
3. Retire l'ancienne forme une fois son dernier usage écarté.

Si la coexistence est impossible ou inutile aux utilisateurs, limite les ruptures prévues à une copie privée. Prévois comment revenir en arrière. Garde les contrôles ciblés pendant le travail et décide à quel point tout doit fonctionner de nouveau.

À ce point, vérifie le tout avec les contrôles statiques du projet et en faisant tourner le produit.
