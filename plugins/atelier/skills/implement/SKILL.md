---
name: implement
description: Réaliser une tâche par petits pas, avec l’essai d’abord et le minimum de code. À employer pour une tâche définie, un nouveau comportement ou une correction.
---

# Implement

Lis d'abord les [règles communes](../../REGLES.md) : elles l'emportent.

Réalise la tâche par petits pas, l'essai d'abord.
À la fin, le relecteur peut rejouer la preuve et voir ce que ton code a changé.

| Situation | Quoi faire |
|---|---|
| Tu as reçu un numéro de ticket | [Retrouver la tâche](cas-particuliers.md#retrouver-la-tâche) |
| Tu écris, modifies ou transmets un essai, ou tu hésites sur la preuve | [Préparer ou transmettre l'essai](essai.md) |
| Les données entrent dans le programme ou changent de forme | [Faire porter les garanties par les types](types.md) |
| Plusieurs chantiers avancent ensemble, un risque bloque la suite ou une série d'éditions se répète | [Organiser ces cas](cas-particuliers.md) |

## 1. Reprends la tâche

Lis la tâche, sa spécification et les décisions qui s'y appliquent. Repère dans le projet :

- l'entrée par laquelle le comportement se voit.
- les essais voisins et la personne qui en a la charge.
- les commandes à lancer avant de rendre le travail.

Relève les échecs déjà présents qui pourraient brouiller la preuve.

## 2. Choisis un petit pas

Choisis un comportement complet, observable par un appelant ou une personne. Traverse les couches qu'il faut, même pour un seul geste. Garde chaque pas isolé, vérifiable et facile à défaire.

Si le pas modifie deux résultats, commence par celui que tu peux montrer seul. Termine sa preuve avant de passer au suivant.

Par exemple, essaie d'enregistrer un titre vide et vérifie le refus prévu. Le traitement d'un titre valide peut faire l'objet du pas suivant.

## 3. Fais échouer l'essai

Pour un comportement ajouté ou corrigé, lance d'abord un essai ciblé sur la version de départ. Écris l'essai s'il manque.

Passe par l'interface convenue. Compare ce que tu observes à ce que dit la tâche. Garde la commande et l'échec précis.

Si l'essai passe déjà, regarde si le comportement existe ou si l'essai laisse passer une erreur.

Une connexion coupée ou un fichier d'essai manquant empêche de juger le comportement. Répare la préparation de l'essai avant de toucher au code.

## 4. Fais passer le même essai

Garde chaque vérification existante. Une seule raison permet d'en changer une : le besoin confirmé a changé. Cite alors ce changement.

Réutilise le code qui porte déjà la règle. Enlève ce qui est prouvé inutile dans le périmètre, y compris dans les consignes et les exemples. Ajoute juste le code qui fait passer l'essai.

Si deux endroits prennent la même décision, fais-la prendre à un seul et utilise son résultat aux deux endroits. Garde un appel direct tant qu'il répond au besoin.

Quand l'essai passe, fais les retouches de lisibilité une par une. Rejoue les contrôles que chaque retouche peut affecter.

## 5. Vérifie le résultat

Relis le diff. Lance les contrôles prévus pour la compilation et les types, puis la suite complète des essais avant de rendre le travail. Si le projet la lance ailleurs, dis où.

Si le pas traverse plusieurs parties de l'application, joue aussi le parcours complet avec `verify`.

Garde les résultats de l'essai avant et après. Note ce qui reste à vérifier pour que le relecteur sache où reprendre.

## C'est fini quand

- La preuve montre l'échec sur la version de départ et la réussite après le changement, ou indique quelle preuve a été possible et sa limite.
- Les changements du diff servent la tâche annoncée.
- Les contrôles prévus ont tourné et leurs résultats sont prêts pour `review`.
