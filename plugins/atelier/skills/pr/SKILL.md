---
name: pr
description: Préparer une PR facile à relire et suivre ses retours et ses contrôles. À employer pour ouvrir, expliquer ou suivre une PR.
---

# Préparer une PR

Lis d'abord les [règles communes](../../REGLES.md) : elles l'emportent.

Prépare une PR que l'on peut relire sans reconstituer le travail.
La personne qui relit doit savoir où regarder, ce qui a été vérifié et ce qui attend sa décision.

| Situation | Quoi faire |
|---|---|
| On te demande seulement un état. | Suis le début de [suivi.md](suivi.md), en lecture seule. Signale un conflit ou un contrôle rouge sans rien modifier ni relancer. |
| On te demande de traiter des retours ou de suivre la PR. | Lis [suivi.md](suivi.md). |
| Un contrôle échoue ou reste inconnu. | Lis [controle-rouge.md](controle-rouge.md). |
| La PR a un conflit. | Lis [conflit.md](conflit.md) avant le reste. |
| Il faut découper le travail ou ranger des commits. | Lis [decoupage.md](decoupage.md). |

## 1. Repère la PR

Pars du lien ou du numéro donné, sinon de la PR de la branche courante. Confirme le dépôt, la branche de base et le commit en tête. Si la PR reste à ouvrir, lis le diff contre sa future base.

## 2. Donne un ordre de lecture

Lis le diff, les commits et la description existante. Donne le but en une phrase avec les mots du projet. Si la description parle d'un ancien état du code, corrige-la à partir du diff courant.

Indique le premier fichier à lire et la décision qu'il montre. Distingue les fichiers qui portent le changement des fichiers générés ou mécaniques.

Choisis le plus petit dessin qui répond à la question du lecteur. Quelques lignes de pseudocode, un arbre, un schéma des échanges ou un extrait du diff suffisent souvent. Place-le près de ce qu'il explique.

## 3. Montre la preuve et le risque

Montre l'avant et l'après avec le même scénario. Utilise la sortie d'un essai ou deux captures si le changement se voit. Donne la commande et le résultat, ou indique ce qui reste non vérifié.

Par exemple, « Avant, Entrée fermait le formulaire et perdait le texte. Après, Entrée valide le champ et le texte reste affiché. » Rejoue le même geste sur la version de départ et sur celle à relire.

Réponds à deux questions.

- Peut-on revenir en arrière, et à quel coût ?
- Qui et quoi peuvent être touchés au-delà des fichiers modifiés ?

Signale les migrations, l'ordre de déploiement et la couverture des essais qui changent la décision de relire ou de livrer. Lie la demande ou la décision d'origine quand elle éclaire le diff.

## 4. Remets la version à relire

Garde en brouillon un travail encore incomplet. Ouvre ou mets à jour la PR dans les limites de la demande. L'ouverture seule s'achève à la remise du lien ou du brouillon.

Demande une relecture indépendante avec `review` sur la version à présenter. La décision et la fusion reviennent à la personne qui relit.

## C'est fini quand

- Le lien ou le brouillon indique le but, le commit et le premier fichier à lire.
- La description donne la preuve avant et après, ou précise ce qui reste non vérifié.
- Le propriétaire connaît les effets possibles et le coût d'un retour.
- Si le changement touche ce qu'il fait, décide ou doit comprendre, son guide change dans la même PR.
- La relecture porte sur la version présentée, ou le bilan indique ce qui manque pour la demander.
