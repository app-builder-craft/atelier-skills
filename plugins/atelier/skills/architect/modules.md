# Remplacer une dépendance et contrôler les imports

Ouvre la section qui correspond au changement.

## Choisir où remplacer une dépendance

| Ce que le module utilise | Comment l'essayer |
|---|---|
| Un calcul pur. | Teste-le directement. |
| Une dépendance locale remplaçable. | Utilise un substitut dans les essais. |
| Un service distant que le projet maîtrise. | Fais passer les appels par un adaptateur de transport. Ajoute un substitut local si les essais le justifient. |
| Un service tiers. | Utilise un substitut qui simule ses réponses et ses échecs. |

Garde les points de remplacement internes privés quand les appelants n'en ont pas besoin.

## Vérifier les imports dans un projet TypeScript

1. Lis la configuration et la commande de contrôle du projet.
2. Choisis de petits points d'entrée publics pour les autres modules et les essais. Laisse les sous-dossiers privés.
3. Complète le contrôle existant. Laisse les imports internes libres hors des essais, réserve les fichiers d'essai à leurs propres essais et vérifie les cycles.
4. Documente la règle et rends la commande facile à retrouver.

Un seul fichier qui réexporte tout ne protège plus les détails du module. Vérifie que chaque point d'entrée montre seulement ce que les autres doivent utiliser.

Joue le contrôle trois fois.

1. Vérifie qu'il réussit au départ.
2. Ajoute un import interne interdit et vérifie qu'il échoue pour la bonne règle.
3. Retire l'import et vérifie que le contrôle réussit de nouveau.
