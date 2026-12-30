---
name: refactor
description: Simplifier un code existant à comportement constant ou migrer ses appelants vers un remplacement. À employer pour un nettoyage, une réorganisation ou le retrait d’une interface.
---

# Refactor

Lis d'abord les [règles communes](../../REGLES.md) : elles l'emportent.

Rends le code plus facile à lire ou à modifier.
À la fin, le lecteur suit le trajet plus vite et les essais montrent que le résultat attendu tient toujours.

| Situation | Quoi faire |
|---|---|
| La gêne est mal localisée ou traverse plusieurs modules | [Trouver où agir](trouver.md) |
| Tu remplaces une interface, un système ou des données déjà utilisés | [Faire migrer les usages avant de retirer](retirer.md) |
| Tu nettoies des changements en cours, un commentaire porte une règle ou l'édition se répète | [Préparer la retouche](retouches.md) |

## 1. Établis le point de départ

Relis le code demandé et ses appelants. Regarde comment le code voisin nomme les choses et traite les erreurs. Relis les essais qui protègent le résultat.

Choisis des cas qui montrent le résultat à conserver :

- les entrées qui comptent, y compris aux limites.
- les sorties et les refus.
- les effets produits et leur ordre, si cet ordre est observable.

Joue les essais de référence avant le premier changement et relève les échecs déjà présents. Si un détour paraît inutile, cherche dans l'historique quelle contrainte l'a fait naître et vérifie si elle existe encore.

## 2. Choisis ce qui gêne la lecture

Demande à un lecteur neuf d'où vient la valeur et ce qui peut la changer. S'il peine à répondre en trente secondes, cherche les appels qu'il doit suivre et les états qu'il doit garder en tête.

- Donne un nom clair à une étape ou à une option difficile à reconnaître.
- Fais apparaître tôt le retour en cas d'erreur.
- Rapproche les décisions qui suivent vraiment la même règle.
- Garde l'état qui change au plus près du code qui s'en sert. Calcule une valeur si on peut la retrouver à partir des autres.

Par exemple, calcule « liste vide » à partir du nombre d'éléments et retire le second état que les appelants devaient tenir à jour.

## 3. Fais une retouche

Remplace un relais qui transmet tout tel quel par un appel direct si cela rend le trajet plus clair. Garde la séparation qui porte un contrat, un nom utile ou un point d'essai.

Avant de retirer une protection, vérifie le cas qu'elle devait couvrir. Retire le commentaire qui répète un code devenu clair. Garde les mentions légales, les contrats publics et les raisons utiles que le code ne peut exprimer.

## 4. Contrôle le changement

Rejoue les essais pertinents après chaque retouche. Retire la retouche si elle casse un attendu, rend la lecture plus difficile ou ralentit un chemin sensible. Consigne toute correction de comportement comme un travail distinct, avec sa propre preuve.

Relis le diff pour voir si chaque ligne modifiée sert la simplification. Relance la compilation et les contrôles du projet. Rejoue avec `verify` les gestes que la retouche a pu affecter.

## C'est fini quand

- Les essais qui expriment le contrat passent, y compris sur les refus et les effets.
- Le diff reste dans le périmètre et le trajet est plus facile à suivre.
- Le compte rendu donne les contrôles réalisés, les écarts constatés et les protections encore en question.
