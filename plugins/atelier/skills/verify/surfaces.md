# Vérifier sans navigateur

## Sur mobile

Démarre la version attendue sur l'appareil ou l'émulateur prévu. Utilise les gestes et les actions d'accessibilité. Observe les écrans et les journaux utiles.

Reviens sur l'écran ou relance l'application si le contrat exige que l'état survive.

## Sur un backend

Appelle le vrai service avec le client du projet. Garde la requête, le statut et le corps utiles.

Vérifie un succès et un refus pertinents. Relis ensuite l'état ou la base d'essai quand le contrat demande de prouver une écriture ou son absence.

## Dans un terminal

Lance la commande publique, en session isolée si elle est interactive. Garde :

- les sorties utiles de la commande.
- son code de sortie.
- ses effets sur les fichiers ou le service.
