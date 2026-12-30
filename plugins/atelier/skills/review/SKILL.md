---
name: review
description: Relire un changement avec un regard neuf et rendre un bilan étayé. À employer avant fusion, après un correctif ou pour examiner un risque précis.
---

# Relire un changement

Lis d'abord les [règles communes](../../REGLES.md) : elles l'emportent.

Relis un changement en lecture seule, avec des preuves que le propriétaire peut retrouver.
À la fin, il doit savoir quoi faire corriger en premier et ce qui reste à vérifier.

| Situation | Quoi lire |
|---|---|
| Revue générale ou changement de comportement, d'essai ou de contrôle | [Le besoin et les défauts](besoin-et-defauts.md) |
| Code réorganisé, nouvelles branches dans la logique ou gros fichier agrandi | [La structure](structure.md) |
| Droits, données sensibles, entrées externes, dépendances ou protections | [La sécurité](securite.md) |
| Écran web ou Android, composant partagé, focus ou annonces | [L'accessibilité](accessibilite.md) |
| Autres composants touchés, format, migration, déploiement, outil ou parcours coûteux | [Ce que cela casse ailleurs](effets-ailleurs.md) |
| Périmètre inhabituel, besoin introuvable, plusieurs avis ou essai qui demande une modification | [Organiser la revue](organiser-la-revue.md) |

## 1. Fixe ce que tu relis

Identifie les deux révisions exactes. Relève les commits et lis les lignes ajoutées et retirées. Si la comparaison est vide ou impossible, arrête la revue et explique pourquoi. Pour un examen sans comparaison, ou pour fixer les exigences de qualité d'un projet, passe par [Organiser la revue](organiser-la-revue.md).

Lis le besoin confirmé, le contrat protégé et les conventions du projet. Avant tout essai, vérifie que ta copie est propre et porte bien la révision annoncée.

## 2. Lis avec un regard neuf

Ouvre les annexes qui correspondent au changement. Un petit changement peut toucher plusieurs domaines. Par exemple, un nouveau bouton peut demander une vérification du besoin, des droits et de l'accès au clavier.

Si tu as écrit le changement, confie la lecture à une personne ou à un agent indépendant. Donne à chaque relecteur les mêmes pièces de départ et une copie en lecture seule. Chacun rend ses constats avant de lire ceux des autres.

## 3. Vérifie tes constats

Avant de retenir un problème, suis le parcours jusqu'au code modifié. Vérifie si un contrôle empêche le problème ou si un essai couvre déjà ce cas. Quand tu as une base, regarde si le défaut y existe déjà.

Pour chaque constat, donne dans cet ordre :

- la gravité, la révision, le fichier et la ligne ;
- le cas qui pose problème et son effet ;
- la preuve et la correction attendue.

## 4. Rends un seul bilan

Ouvre le bilan par les alertes graves, quel que soit le regard qui les a trouvées. Signale toute perte de protection, même annoncée. Réunis les doublons et tranche les désaccords par le contrat ou par un essai.

Garde deux conclusions lisibles, l'une sur la conformité au besoin et l'autre sur la qualité technique. Distingue ce qui bloque, ce qu'il faut corriger et ce que tu suggères. Une revue peut se conclure sans constat.

## C'est fini quand

- Le bilan nomme la version relue, chaque preuve et ce qui reste « non vérifié ».
- Les alertes graves se voient dès l'ouverture. Le propriétaire a l'ordre des corrections.
- Les conclusions sur le besoin et la qualité technique sont visibles.
- Les relecteurs ont travaillé en lecture seule. La décision revient au propriétaire.
