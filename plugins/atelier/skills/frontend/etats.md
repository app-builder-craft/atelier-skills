# Quand l'état est partagé ou anticipé

Garde l'état près de son usage. Un menu ouvert peut vivre dans son composant.

Quand plusieurs parties se servent du même état, choisis son emplacement selon l'usage :

- le parent pour des composants voisins.
- l'adresse de la page pour les filtres à retrouver ou à partager.
- le mécanisme du projet pour les données du serveur et leur cache.
- un contexte pour des valeurs communes qui changent peu.
- un état global pour ce qui doit être partagé dans toute l'application.

Si l'affichage anticipe la réponse du serveur, garde l'état précédent et restaure-le en cas d'échec. Annule ou ignore les lectures parties avant le geste : une réponse en retard remettrait l'ancienne valeur. Après la réponse, affiche la valeur confirmée par le serveur.
