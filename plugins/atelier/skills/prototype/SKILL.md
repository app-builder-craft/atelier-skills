---
name: prototype
description: Construire une maquette jetable pour trancher une question de conception. À employer pour éprouver une logique, un écran, une interaction ou une architecture inédite.
---

# Prototype

Lis d'abord les [règles communes](../../REGLES.md) : elles l'emportent.

Fais une maquette qu'on peut ouvrir et essayer en quelques minutes.
À la fin, le propriétaire peut choisir à partir de ce qu'il a fait et vu.

| Question à trancher | Quoi faire |
|---|---|
| Que se passe-t-il après chaque action ? | Lis [logique.md](logique.md). |
| Quel écran ou quel geste fonctionne le mieux ? | Lis [variantes.md](variantes.md). |
| Quelle forme donner à un échange inédit entre deux parties du code ? | Lis la partie architecture dans [logique.md](logique.md). |
| Quelles données restent après fermeture ? | Lis la partie stockage dans [logique.md](logique.md). |

## 1. Choisis ce que tu veux apprendre

Pars de la demande et de ce qui existe déjà dans le projet. Écris la question en tête de la maquette et dis ce que le propriétaire pourra observer en l'essayant.

Par exemple, pour comparer deux façons de retrouver un brouillon, demande au propriétaire de revenir au même texte depuis deux écrans. Il pourra dire à quel endroit il a hésité et quel geste lui vient le plus naturellement.

Clarifie la question si la réponse change la forme de la maquette. Si l'exploration est autorisée et que tu dois avancer sans réponse immédiate, choisis la forme suggérée par le projet et écris ton hypothèse dans la démo.

## 2. Prépare une maquette facile à refaire

Travaille dans une copie isolée. Place la maquette près du module ou de l'écran concerné et donne-lui un nom qui indique son rôle. Garde seulement les éléments utiles pour répondre à la question.

Utilise des données fictives en mémoire et simule les actions qui écriraient dans un service.

Prépare un démarrage simple et vérifie-le à la main. Vérifie aussi que les parcours prévus peuvent être joués du début à la fin. Pour un écran, vérifie les commandes de la maquette au clavier et à la souris.

## 3. Fais essayer

Donne au propriétaire le fichier à ouvrir ou la commande à lancer. Indique les parcours à jouer et les variantes à comparer. Montre-lui à quel endroit l'écran ou l'état doit changer et laisse-le aussi essayer dans l'ordre qu'il veut.

Demande ce qui l'a surpris ou l'a fait hésiter. Il peut retenir une variante entière, prendre un geste de l'une et une disposition de l'autre, ou demander un nouvel essai.

## 4. Garde le choix et l'essai

Note dans le document de décision du projet la question, le choix confirmé et sa raison. Si un court extrait montre mieux la décision, cite-le et indique de quelle maquette il vient.

Conserve la démo rejouable à part et lie-la à cette décision. La réalisation reprend le choix validé avec les contrôles du projet.

## C'est fini quand

- Le fichier s'ouvre ou la commande démarre la maquette. Les parcours indiqués sont jouables.
- Le propriétaire a pu comparer les effets sur les mêmes cas et confirmer son choix.
- La décision est écrite et son lien permet de retrouver et rejouer la maquette.
