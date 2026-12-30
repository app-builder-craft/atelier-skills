# Vérifier la cible quand l'essai dévie

## La cible répond, mais le parcours est coincé

Reprends le contrôle en lecture seule. Si le contrôle reste bon alors que le parcours est coincé, repars d'un état connu ou relance ce que ton essai a démarré.

## L'instance est partagée

Si l'isolement est impossible, coordonne l'accès et arrête les gestes qui risquent d'altérer une session partagée. Nettoie ce que ta tentative a créé et laisse l'instance en service.

## Tu as dû prendre une cible de remplacement

Si tu as travaillé sur une cible de remplacement, indique les différences qui restent à éprouver sur la vraie cible. Par exemple, un serveur déjà préparé laisse le démarrage sur un stockage vide à vérifier.
