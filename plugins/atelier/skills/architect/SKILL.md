---
name: architect
description: Concevoir les données, modules et interfaces avant le code. À employer quand une décision structurelle touche plusieurs parties ou que les contournements se répètent.
---

# Architect

Lis d'abord les [règles communes](../../REGLES.md) : elles l'emportent.

Dessine deux façons de ranger les données et de faire travailler les modules ensemble.
À la fin, on sait qui peut modifier chaque donnée, comment appeler le code et quoi vérifier.

| Situation | Quoi faire |
|---|---|
| Un besoin nouveau change une forme existante, ou les contournements s'accumulent. | Lis [refonte.md](refonte.md). |
| API ou opération à rejouer ou à reprendre. | Lis [contrat.md](contrat.md). |
| Tu dois remplacer une dépendance dans les essais ou vérifier les imports TypeScript. | Lis [modules.md](modules.md). |
| Un écran montre un menu, un droit, un champ sous condition ou un calcul. | Lis [service-et-ecrans.md](service-et-ecrans.md). |
| Tu crées un projet, tu y ajoutes un côté, ou un changement du service touche un écran. | Lis [projet.md](projet.md). |
| Une bibliothèque, un moteur ou un service extérieur est envisagé. | Lis [outil.md](outil.md). |
| L'interface est contestée ou difficile à changer. | Utilise `challenge` si plusieurs propositions indépendantes peuvent aider. |

## 1. Suis les données

Lis `BESOIN.md`, puis suis le changement dans le code et les essais. Relis les décisions déjà prises sur le sujet.

Repère les usages.

- Qui lit les données et qui peut les modifier.
- Quelles lectures et écritures reviennent le plus souvent.
- Quelles règles doivent rester vraies si deux opérations se produisent ensemble.

Isole les écritures qui peuvent se gêner. Partage une structure si elle sert à faire respecter la même règle. Garde le calcul local à chaque usage si leur donner un code commun les lie inutilement.

## 2. Dessine les deux formes

Esquisse pour chacune les types, les opérations proposées et la part prise en charge par chaque module. Écris un appel typique, ce qu'il renvoie et les cas où il échoue. Précise l'ordre des appels si l'appelant doit en suivre un.

Donne un seul responsable à chaque donnée et une façon claire d'accomplir chaque tâche. Compare ce que l'appelant doit savoir ou décider pour obtenir le même résultat avec les deux formes.

Fais porter une règle par les données quand cela rend impossible un état incohérent. Par exemple, donne à un brouillon un état parmi « ouvert », « envoyé » et « retiré ». Deux indicateurs « envoyé » et « retiré » laisseraient croire que les deux états peuvent arriver ensemble.

Choisis la structure selon ce que le code fait. Une table ou une union de types peut rassembler des cas dispersés. Un index ou une file peut servir un accès fréquent.

Garde le code direct si la règle est locale et si la nouvelle structure ne retire ni répétition ni état incohérent.

## 3. Vérifie l'interface que les autres utiliseront

Imagine le module supprimé. Si la complexité disparaît avec lui, retire l'intermédiaire. Si chaque appelant devrait réapprendre les mêmes règles, garde-les dans le module derrière quelques opérations simples.

Vérifie le comportement par l'interface que les appelants utilisent. Garde les contrôles existants tant que leur preuve reste nécessaire.

Valide et convertis les données à l'entrée, y compris celles d'un service tiers. Utilise ensuite les types du projet et revérifie les droits et l'état au moment où l'action en dépend.

Garde les types du transport dans l'adaptateur. Isole les calculs qui tournent sans accès externe.

## 4. Note le choix

Consigne à part une décision à la fois difficile à inverser, surprenante sans contexte et issue d'un vrai compromis. Écris le contexte, le choix et sa raison dans le support du projet. Donne la forme retenue et sa transition à `plan`.

## C'est fini quand

- La forme retenue et ses règles sont lisibles avec un exemple d'appel.
- On sait qui modifie chaque donnée et comment jouer les contrôles.
- Le choix et les étapes pour y arriver sont prêts pour le plan.
