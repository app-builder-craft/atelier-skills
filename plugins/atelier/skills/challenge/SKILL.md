---
name: challenge
description: Comparer des solutions ou éprouver une proposition tant qu'elle est modifiable. À employer quand une hypothèse fragile ou un choix coûteux mérite des preuves.
---

# Challenge

Lis d'abord les [règles communes](../../REGLES.md) : elles l'emportent.

Éprouve une proposition tant qu'il est encore facile de la changer.
À la fin, le propriétaire sait ce qui tient à l'essai, ce qui échoue et ce qui demande une décision.

| Situation | Quoi faire |
|---|---|
| Le changement est mécanique, local et réversible, ou un essai simple tranche le doute. | Un seul agent joue le contrôle, rapporte le résultat et s'arrête. |
| Une affirmation importante dépend d'une règle, d'un autre module ou d'une hypothèse fragile. | Suis cette page avec un lecteur neuf en lecture seule. |
| Le choix est durable, des solutions très différentes sont plausibles ou plusieurs regards peuvent trouver des défauts distincts. | Lis [concurrence.md](concurrence.md), aussi si le propriétaire demande plusieurs avis. |
| Un autre modèle autorisé pourrait voir un point qui a échappé au premier. | Partie second avis dans [concurrence.md](concurrence.md). |

## 1. Cadre la question

Reformule le but, la règle à respecter et ce que coûterait une erreur. Prends le périmètre demandé et clarifie l'intention si le besoin et le changement se contredisent.

Pour du code sans périmètre donné, prends les changements depuis l'ancêtre commun avec la branche de base, y compris les modifications en cours. Si l'auteur joue lui-même le contrôle, présente le résultat comme son propre contrôle.

## 2. Donne au lecteur de quoi essayer

Écris pour toi l'affirmation à vérifier et pourquoi elle compte. Au lecteur, donne un petit morceau à examiner, les règles qu'il doit respecter et les preuves utiles, y compris celles qui fragilisent la proposition. Garde la conclusion et le raisonnement de l'auteur à part.

Demande-lui de chercher ce qui risque de faire échouer la proposition.

- Une hypothèse cachée.
- Un cas limite ou une dépendance oubliée.
- Un écart aux règles.

La session principale coordonne et reçoit le résultat du lecteur.

Par exemple, « un double clic n'ajoute qu'une ligne » se vérifie en déclenchant deux fois l'action et en comptant les lignes enregistrées.

## 3. Rejoue les constats

Demande la commande, le résultat obtenu et celui qui était attendu. Pour un plan, essaie un petit scénario sur une maquette ou sur le projet actuel. Rejoue les constats sur la bonne version et regroupe ceux qui ont la même cause.

Relis chaque constat dans cet ordre.

1. Si la règle a été comprise de travers, clarifie-la.
2. Si le défaut se reproduit, garde-le avec sa preuve.
3. Si le problème est un compromis réel, rends-le visible. Donne la raison pour chaque objection infirmée.

Écris « non vérifié » pour un risque sans preuve.

## 4. Rends le résultat

Dans un audit demandé, rends les défauts sans modifier la proposition. Dans une conception déjà autorisée, retravaille la proposition à partir des constats. Si elle change, donne le morceau modifié à un lecteur neuf.

Arrête après trois cycles au plus, dès que les objections restantes sont mineures ou déjà traitées, ou à la demande du propriétaire. S'il reste un défaut important au troisième cycle, soumets-le au propriétaire. La revue finale revient à un lecteur indépendant.

## C'est fini quand

- Le résultat donne l'intention, les commandes rejouées et ce qu'elles ont montré.
- Les défauts confirmés, les compromis et les constats écartés ont chacun une raison ou une preuve.
- Les questions encore ouvertes et le motif d'arrêt sont écrits.
