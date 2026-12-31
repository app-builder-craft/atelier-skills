---
name: plan
description: Transformer un besoin confirmé en plan technique et tâches vérifiables. À employer quand le travail demande un ordre, plusieurs séances ou une répartition entre agents.
---

# Plan

Lis d'abord les [règles communes](../../REGLES.md) : elles l'emportent.

Pars d'un besoin confirmé et écris comment le réaliser.
À la fin, chaque agent peut prendre une tâche prête et vérifier seul son résultat.

| Situation | Quoi faire |
|---|---|
| Fonction déjà livrée. | Fiche de changement dans [evolutions.md](evolutions.md). |
| Fonctions vérifiables séparément. | Carte des fonctions dans [evolutions.md](evolutions.md). |
| Migration de nombreux appelants. | Partie migration dans [evolutions.md](evolutions.md). |
| Solution inconnue ou reprise après une absence. | Essais ou journal dans [essais.md](essais.md). |

## 1. Relis le besoin

Ouvre `BESOIN.md` et vérifie son oui daté. Reprends les réponses déjà données dans le briefing. Si un choix d'usage manque ou a changé, fais-le confirmer avec `briefing` avant de planifier la partie concernée.

## 2. Écris comment le réaliser

Lis le code et les décisions du projet. Écris le plan technique à côté de `BESOIN.md` et indique les sections qu'il réalise.

Écris ce que l'agent doit retrouver dans le plan.

- Les parties du code et les échanges qui vont changer, sur le web, le mobile et le service. Un côté qui ne change pas est dit.
- Les risques et ce que tu feras en premier pour les réduire.
- Les commandes complètes et les essais à jouer.
- Les dossiers, les versions, les exemples de style et les limites du travail.

Si la structure du code reste à choisir, utilise `architect`.

Vérifie le comportement par un point d'entrée que l'appelant utilise déjà. Choisis celui qui montre le plus directement le résultat, de préférence au niveau le plus proche de l'usage. Reprends un essai voisin avant d'ajouter un nouveau point de contrôle et montre au propriétaire où il verra le résultat.

## 3. Découpe le travail

Commence par ce qui débloque la suite. Traite les gros risques dès que leurs prérequis sont prêts.

Fixe les contrats partagés entre le web, le mobile et le service avant de répartir les tâches qui en dépendent, et ordonne celles qui écrivent sur les mêmes données.

Découpe par petit parcours complet. Par exemple, « retrouver un brouillon après rechargement » forme une tâche qu'on peut essayer depuis l'écran.

Pour chaque tâche, écris les éléments suivants.

- Son titre, le passage du besoin et le résultat attendu.
- Ses prérequis, la copie et les fichiers où l'agent peut travailler.
- Le contrôle à lancer, le résultat attendu, les refus à vérifier et la personne qui relira.

Une tâche doit tenir dans une séance. Scinde-la si elle réunit deux changements indépendants ou trop de critères. Une tâche sans prérequis ouvert peut être prise seule.

## 4. Prépare les contrôles et fais relire

Prévois un contrôle après chaque tâche et un essai d'ensemble aux étapes importantes. Place la mesure initiale ou l'essai qui échoue avant la correction dans l'ordre de livraison. La tâche suivante de la même chaîne attend que ce contrôle donne le résultat prévu, y compris pour les modifications automatisées.

Présente le plan et le découpage ensemble au propriétaire. Garde un index ordonné des tâches et de ce qui les bloque dans le support du projet. Si un autre travail a des tâches encore ouvertes, mets le nouveau plan à part.

## C'est fini quand

- Le plan renvoie au besoin confirmé et le propriétaire a accepté le plan et le découpage.
- Chaque tâche prête tient dans une séance et indique quoi essayer et quel résultat attendre.
- Les tâches sont dans l'ordre, avec leurs dépendances et les contrôles du projet. La réalisation commence dans une étape distincte.
