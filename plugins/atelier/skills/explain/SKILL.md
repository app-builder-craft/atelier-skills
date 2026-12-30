---
name: explain
description: Réexpliquer un message, le fonctionnement d'un code ou la raison d'un choix passé. À employer quand le propriétaire veut retrouver le fil ou comprendre un mécanisme.
---

# Explain

Lis d'abord les [règles communes](../../REGLES.md) : elles l'emportent.

Explique le point qui manque au lecteur.
Il doit pouvoir situer le résultat, suivre le code ou retrouver la raison d'un choix.

| Situation | Quoi faire |
|---|---|
| « Attends, j'ai perdu le fil », ou un appel sans sujet | Lis [dernier-message.md](dernier-message.md). |
| « Comment ça marche ? » | Suis cette page. |
| « Pourquoi ce choix ? » | Lis [choix-passe.md](choix-passe.md). |
| « Explique-moi tout ce changement » | Suis cette page et lis [choix-passe.md](choix-passe.md). Mène les deux recherches séparément, en parallèle si possible, puis relie leurs résultats. |

## 1. Repère le point à expliquer

Pars de la question et de ce que le lecteur sait déjà. S'il va corriger un défaut, montre le trajet de la donnée qui pose problème. S'il cherche où ajouter une fonction, montre qui est responsable du comportement.

Si la question peut désigner deux choses, dis ce que tu as compris et pars des indices de l'échange. Donne le détail qui sert à la demande.

## 2. Suis le code en lecture seule

Pars d'une action ou d'une entrée concrète. Remonte au point d'entrée, puis lis le code dans l'ordre où il s'exécute.

Aux endroits où le trajet change, relève ce qui permet de le retrouver.

- Indique qui reçoit l'entrée et vérifie sa forme.
- Repère qui garde ou modifie les données.
- Suis ce qui passe d'une couche à l'autre.
- Retrouve le résultat ou l'erreur qui revient au lecteur.

Appuie-toi sur les fichiers et les essais qui montrent ce trajet. Si c'est utile, demande à un agent autorisé qui découvre le sujet de le reconstruire en lecture seule. Garde assez de repères pour qu'un autre lecteur puisse retrouver les points de passage.

## 3. Raconte le trajet au lecteur

Commence par une ou deux phrases qui répondent directement. Si le terme est nouveau pour le lecteur, définis-le puis dis ce qu'il désigne ici.

Par exemple, pour expliquer le bouton « Exporter », tu peux partir de ce qu'on voit. « Le clic demande un fichier au serveur. Dès qu'il le reçoit, le navigateur lance le téléchargement. » Puis montre où lire le code qui fait ces deux choses.

Approfondis à la demande. Montre un cas limite ou un extrait si cela éclaire la question. Dans une réponse unique, donne les détails dont le lecteur a besoin pour l'usage annoncé.

Dessine si le trajet ou la disposition devient plus facile à suivre. À partir de trois éléments, redessine en ajoutant une pièce à la fois. Montre par exemple la demande au service, puis le stockage, puis le retour à l'écran.

## C'est fini quand

- La première réponse tient en une ou deux phrases et répond au point demandé.
- Pour le fonctionnement, le lecteur peut refaire le trajet avec les fichiers ou les essais indiqués.
- Les raisons documentées, les déductions et les questions sans réponse se distinguent quand une décision est en jeu.
