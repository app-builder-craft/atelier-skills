---
name: triage
description: Classer les signalements, reconnaître les doublons et vérifier les défauts. À employer pour une file de tickets, un nouveau rapport ou une contribution externe.
---

# Trier un signalement

Lis d'abord les [règles communes](../../REGLES.md) : elles l'emportent.

Vérifie ce qu'un signalement apporte et prépare la suite.
Le propriétaire doit savoir si le problème est établi, si quelqu'un le suit déjà et quelle action il peut décider.

| Situation | Quoi faire |
|---|---|
| Plusieurs demandes attendent un tri. | Lis [file.md](file.md). |
| La demande contient une PR à éprouver. | Lis [contribution.md](contribution.md). |
| Un choix reste ouvert, ou il faut transmettre, clore ou publier. | Lis [decisions.md](decisions.md). |

## 1. Lis la demande

Vérifie le dépôt et le suivi des demandes. Conserve le lien et l'identifiant de la source.

Lis le texte et les réponses, puis les pièces, les dates et les étiquettes. Signale les pièces inaccessibles.

Relève ce qui permet de refaire l'essai.

- La version et l'environnement.
- Le geste qui déclenche le problème et sa fréquence.
- Le résultat attendu et le résultat observé.

Reprends les notes de tri et relève ce que la réponse a éclairci avant de poser une question. Si la source a déjà été traitée, reprends son résultat.

## 2. Cherche un ticket lié

Cherche par le sens de la demande, le message d'erreur, le geste et la version. Cherche aussi le lien d'origine. Vérifie si la fonction existe déjà ou si le propriétaire a écarté cette idée auparavant.

- **Doublon certain.** Si le message d'erreur est identique, si la cause commune est prouvée, ou si la fonction, le geste et le défaut concordent tous les trois, propose de rattacher la récidive au ticket existant avec son lien.
- **Lien plausible.** Signale le rapprochement et suspends la création.
- **Simple ressemblance.** Poursuis la recherche. Un vieux ticket clos donne une piste de régression.

Par exemple, deux rapports disent « la page se ferme ». Si l'un survient à l'enregistrement et l'autre à l'ouverture, cherche un indice commun avant de les rattacher.

## 3. Éprouve le défaut

Vérifie un défaut avec les étapes signalées, sur la version pertinente. Suis le chemin du symptôme dans le code ou l'historique. Cherche s'il vient d'une dépendance, d'une régression ou d'une correction déjà engagée.

Note ce que l'essai montre et garde la mesure pour une lenteur. Si la preuve manque, sépare les faits acquis de la question qui permettrait de conclure. Appuie toute orientation sur un chemin de code ou une signature vérifiée.

## 4. Propose la suite

Distingue la nature et l'état. Pour un défaut ou une amélioration, propose une nature et un seul état selon les étiquettes du projet.

- À examiner ou en attente d'information. Après une réponse, repasse par l'examen.
- Prêt pour un agent ou pour une personne.
- Sans suite, avec le motif.

Explique la recommandation par les faits. Propose un nouveau ticket pour un défaut clair, encore présent et sans doublon plausible. Signale tout état contradictoire ou toute étiquette inconnue avant d'écrire.

## C'est fini quand

- L'avis donne la nature et l'état proposés, ou la réponse adaptée à la demande.
- Les faits, les rapprochements et les limites de l'essai sont lisibles.
- La prochaine action est précise et les écritures restent dans le mandat.
