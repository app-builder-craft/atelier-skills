# Essayer une logique

À lire pour éprouver des états, des données ou des échanges.

## 1. Monte la démo

Prépare un seul fichier HTML autonome. Il s'ouvre directement sans installation ni serveur.

Isole la logique dans un petit module sans accès à la page, au réseau ni au stockage. Choisis la forme qui répond à la question.

- Une fonction qui calcule le prochain état si chaque action fait évoluer les mêmes données.
- Une machine à états si l'essai porte sur les passages autorisés d'un état à un autre.
- Des fonctions qui transforment les données si tu veux surtout comparer les résultats d'un calcul.

## 2. Rends les états visibles

Écris la question dans la page et nomme les commandes avec les mots du projet. Montre tout l'état utile après chaque action, y compris lorsqu'une action est refusée.

Prévois des boutons pour agir librement et des parcours guidés qui repartent d'un état connu. Chaque pas guidé exécute vraiment l'action dans la maquette. Fais jouer un cas normal, un cas limite et une action qui doit être refusée.

## Architecture inédite

Compare deux ou trois maquettes du même échange sur les mêmes cas. Prépare la même suite d'appels pour chaque forme, puis montre les résultats et les refus obtenus.

## Essai de stockage

Si l'essai porte précisément sur les données gardées après fermeture ou sur la reprise, utilise un stockage local jetable et indique qu'il appartient à la maquette. Fais fermer et rouvrir la démo pour vérifier ce qui a été gardé.
