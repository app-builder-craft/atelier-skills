---
name: frontend
description: Construire un écran web avec ses états, ses interactions, son accessibilité et ses mises en page. À employer pour créer ou modifier une interface web.
---

# Frontend

Lis d'abord les [règles communes](../../REGLES.md) : elles l'emportent.

Construis un écran web qui permet d'aller au bout d'un geste.
À la fin, tu peux montrer ce qui se passe quand le geste réussit, attend ou échoue.

| Situation | Quoi faire |
|---|---|
| Le style ou le périmètre reste à choisir | [Comparer les options](choix.md) |
| Plusieurs composants se partagent une valeur ou l'écran anticipe la réponse du serveur | [Placer l'état](etats.md) |
| L'écran lit ou envoie quelque chose | [Ne jamais laisser sans réponse](reponses.md) |
| L'écran montre un menu, un droit, un champ sous condition ou un calcul | [Qui décide](../architect/service-et-ecrans.md) |
| L'écran contient un formulaire, un dialogue, un tableau, une animation ou un contrôle sur mesure | [Essayer ces interactions](interactions.md) |

## 1. Décris l'écran

Écris son contrat en quelques lignes :

- qui ouvre l'écran et ce que cette personne cherche.
- le geste principal et le résultat qu'elle doit voir.
- les états à montrer pendant le geste et après la réponse.
- ce qui doit rester lisible sur un écran étroit.

Relie chaque contrôle au parcours. Reprends les composants, les couleurs et les espacements du projet. Garde la même hiérarchie de titres et de texte que sur les écrans voisins.

## 2. Construis le geste et son retour

Compose des composants à une responsabilité à partir de ceux du projet. Le code qui charge une liste peut transmettre les éléments et les actions au composant qui les affiche. Le chargement, l'envoi et le traitement de la réponse restent ainsi au même endroit.

Prépare les états dont le parcours a besoin :

- **Attente.** Montre que le geste est pris en compte. Pendant le chargement, réserve la place du contenu si elle est connue.
- **Vide.** Explique ce qui manque et indique une suite si elle existe.
- **Succès.** Montre le résultat à l'endroit où la personne le cherchera.
- **Refus ou erreur.** Dis ce qui bloque et comment reprendre. Préserve la saisie quand une reprise est possible.

Exemple. Après « Enregistrer », un refus laisse le texte dans le champ et affiche la raison à côté.

## 3. Essaie l'écran qui tourne

Pars de la largeur utile la plus étroite. Aux largeurs du projet et au zoom, essaie des textes fictifs courts, longs et vides. Regarde ce qui déborde, ce qui se lit en premier et ce qu'on peut toucher.

Utilise un bouton pour agir et un lien pour naviguer. Vérifie le titre de la page, sa langue et le texte de remplacement des images utiles.

Fais le parcours avec Tab et le lecteur d'écran. Vérifie :

- le nom des contrôles, les titres et l'annonce des changements.
- l'ordre du focus, sa visibilité et l'accès au contenu principal.
- le contraste et les indications qui permettent de comprendre le résultat même sans distinguer les couleurs.

Mesure le contraste des textes et des contrôles. Regarde la console après le geste et relève les problèmes d'accessibilité. Avec `verify`, lis la réponse du serveur pour un envoi et rouvre l'élément pour voir ce qui a été enregistré.

## C'est fini quand

- Chaque état prévu a été vu dans le navigateur aux largeurs utiles.
- Les gestes et la reprise après erreur fonctionnent au clavier.
- Les contrôles du projet ont tourné. Les défauts corrigés ont été rejoués et les vérifications manquantes sont nommées.
