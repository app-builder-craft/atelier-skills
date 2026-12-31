---
name: briefing
description: Mener le briefing complet d’une application ou d’un ajout avec le propriétaire, jusqu’à BESOIN.md confirmé. À employer quand il demande un briefing ou décrit un besoin nouveau.
---

# Briefing

Lis d'abord les [règles communes](../../REGLES.md) : elles l'emportent.

Ce que l'on demande et ce que l'on veut vraiment diffèrent souvent. « Un tableau de bord » peut vouloir dire « je ne sais plus où en sont mes essais ». Le moment le moins cher pour le découvrir est avant la première ligne de code.

Il faut le propriétaire en face. S'il n'est pas là, note ce qui manque et arrête-toi.

Il veut seulement éprouver une idée, hors de tout projet ? Suis les étapes 1 et 2, puis résume dans la conversation, sans écrire de fichier.

## 1. Dis ce que tu as compris

En une phrase, avec tes mots : le but, et le problème derrière la demande. Ajoute ce qui te manque pour en être sûr. Cherche d'abord toi-même tout ce qui se vérifie dans le projet, le service ou la documentation. Le propriétaire répond aux **choix**, jamais aux **faits**.

Si le besoin est encore flou et que les décisions à éclaircir demandent plusieurs séances, ou si tu reprends un tel briefing, lis [seances.md](seances.md).

Si une autre personne détient une réponse nécessaire que le propriétaire ne peut pas donner et que tu ne peux pas vérifier, lis [questionnaire.md](questionnaire.md).

## 2. Pose tes questions

Chaque question porte ta réponse recommandée et sa raison. « Oui » doit suffire pour l'accepter. Se tromper à voix haute aide : on corrige plus vite qu'on n'invente.

- **Le problème n'est pas encore clair** (pour qui, pourquoi maintenant, à quoi on verra que c'est réussi, la vraie contrainte) : **une question à la fois**. Chaque réponse peut changer la suivante.
- **Le problème est clair** : regroupe en un tour toutes les questions qui ne dépendent pas les unes des autres, numérotées. Celles qui dépendent d'une réponse attendent le tour suivant.

Méfie-toi des réponses qui sonnent bien : « moderne », « évolutif », « comme les autres applications ». Demande : « Si tu n'avais à te justifier devant personne, que voudrais-tu ? »

Quand la solution reste ouverte, propose des pistes avant de choisir : [pistes.md](pistes.md).

**Toujours, avant d'écrire**, passe [ensemble.md](ensemble.md) : web, mobile et service pour chaque fonction, capacités du téléphone, technologies.

## 3. Fixe les mots

Un mot vague cache deux idées. « Compte », est-ce la personne ou son abonnement ? Propose un mot par notion, et vérifie-le avec un cas limite inventé. Si le code ou le service dit autre chose que le propriétaire, montre l'écart et demande lequel a raison. Écris chaque mot fixé tout de suite, dans une partie « Les mots du projet » de `BESOIN.md`, sans détail technique. Si le besoin est déjà confirmé, écris-le dans la proposition.

## 4. Écris BESOIN.md

**Le fichier porte déjà un oui daté ?** Garde ce qui est en vigueur. Écris les changements à part, sous « Proposition à confirmer », et intègre-les seulement après son nouveau oui.

Place `BESOIN.md` à la racine du projet entier, un seul pour le web, le mobile et le service. Pars du [modèle](modele.md), sauf si le projet en a déjà un. Remplis chaque partie avec les mots du propriétaire :

- chaque personne, ce qu'elle peut faire **et ce qu'elle ne peut pas faire** ;
- chaque parcours, du début à la fin, y compris quand cela échoue ;
- chaque décision, avec sa raison ;
- **ce que l'on ne fait pas** : la moitié des malentendus vient de là ;
- ce qui reste ouvert, et à quoi on verra que c'est réussi.

Le comment (dossiers, bibliothèques, essais) n'y va pas : il se décide au moment du plan. Seule exception, la technologie de chaque côté, que le propriétaire choisit.

## 5. Obtiens un vrai oui

Relis avec lui, ligne par ligne si besoin. Ces réponses ne sont **pas** un oui : « fais comme tu penses », « ça a l'air bien », un silence. Repose alors la question avec deux choix concrets.

Au oui, écris la date et ses mots en tête du fichier. **Puis arrête-toi** : la suite se lance dans une autre demande.

## C'est fini quand

- Tu peux prévoir ses réponses aux trois questions que tu poserais encore.
- [ensemble.md](ensemble.md) est passé en entier : aucune case vide, aucune capacité oubliée.
- Aucune hypothèse n'est restée silencieuse : chacune est confirmée, ou écrite dans « Encore ouvert ».
- `BESOIN.md` porte son oui daté.

Si après plusieurs tours tu ne prévois toujours pas ses réponses, dis-le : il manque quelque chose de fondamental, et une question de plus ne le trouvera pas.
