# Ton guide

Ce guide est pour toi, le propriétaire. Il dit quoi faire, quoi demander et quoi décider pour créer une application, sans connaître le code. L'IA a ses propres [règles](plugins/atelier/REGLES.md). Les deux avancent ensemble : quand une règle change, ce guide change aussi.

Dernière mise à jour : 1er janvier 2027.

## 1. Les quatre dépôts

| Dépôt | À quoi il sert |
|---|---|
| [atelier-web](https://github.com/app-builder-craft/atelier-web) | construire le site, avec Angular **ou** React |
| [atelier-mobile](https://github.com/app-builder-craft/atelier-mobile) | construire l'application Android, en Kotlin |
| [atelier-server](https://github.com/app-builder-craft/atelier-server) | construire le serveur, avec Go, ASP.NET **ou** Rust |
| [atelier-skills](https://github.com/app-builder-craft/atelier-skills) | les méthodes et les règles que l'IA suit partout |

Une application emploie **un seul** outil par côté. Angular et React servent au site, jamais au téléphone : l'application Android est toujours en Kotlin. Un serveur qui existe déjà, en Laravel par exemple, continue de marcher avec le site et l'application, s'il publie son contrat.

## 2. Créer une application, étape par étape

Avant de commencer, [prépare ton ordinateur](https://github.com/app-builder-craft/atelier-web/blob/main/docs/proprietaire/atelier.md), puis [installe ou mets à jour les skills](README.md#installer).

| Étape | Ce que tu demandes | Ce que tu fais |
|---|---|---|
| 1. Raconter ton besoin | « Mène le briefing d'une application de suivi des prêts. » | tu réponds aux questions, puis tu dis oui à `BESOIN.md` |
| 2. Découper le travail | « Découpe le besoin confirmé. » | tu acceptes l'ordre des tâches |
| 3. Créer le projet | « Crée le projet et prépare la ligne pour GitHub. » | tu colles la ligne que l'IA te donne, une seule fois |
| 4. Choisir le style | « Fais-moi essayer trois directions. » | tu choisis ce qui te plaît |
| 5. Construire | « Répartis les tâches entre plusieurs agents. » | rien, sauf si une question d'usage apparaît |
| 6. Essayer | « Lance l'application et montre-moi le parcours. » | tu essaies toi-même et tu dis ce qui te gêne |
| 7. Faire relire | « Prépare la PR et suis ses contrôles. » | une personne relit et fusionne, jamais l'IA |
| 8. Mettre en ligne | « Prépare la version et le retour en arrière. » | tu décides du moment |

L'IA ne construit rien avant ton oui dans `BESOIN.md`.

## 3. Avant un briefing, réfléchis à ceci

- Qui va s'en servir ? Que peut faire chacun, et que ne doit-il pas pouvoir faire ?
- Jusqu'à quand, et sur quoi, chaque action est-elle permise ?
- Faut-il un site, une application mobile, ou les deux ?
- Que doit savoir faire le téléphone : photo, position, micro, scanner, notifications, travail sans réseau ? L'ajouter plus tard demande une nouvelle version chez Google.
- Quelles pages mobiles doivent pouvoir changer de **forme** sans passer par Google ? Et l'un de leurs formulaires doit-il réagir pendant qu'on écrit ? Réponds dès la première version : après, il en faudra une nouvelle.
- Que doit dire l'application quand il n'y a plus de réseau, quand une demande est refusée, quand quelqu'un n'a plus un droit ? Ces mots sont à toi.
- Avec quoi dessiner le site : CSS simple, Tailwind ou Material ? L'IA te recommande, tu choisis. Sur Android, c'est toujours Material de Google.
- En quelles langues, et laquelle par défaut ? Les messages du serveur et le menu doivent suivre aussi.
- Le projet sera-t-il public ou privé sur GitHub ? Et qui relira le travail ?
- Où le site et le serveur seront-ils hébergés, et qui paie ?
- L'application ira-t-elle sur Google Play ? Ouvre le compte tôt : il coûte 25 $ une fois, et un compte personnel doit d'abord faire essayer l'application par [12 personnes pendant 14 jours](https://support.google.com/googleplay/android-developer/answer/14151465).
- Qu'est-ce que tu ne veux **pas** ?
- À quoi verras-tu que c'est réussi ?

Tu choisis aussi une technologie par côté, une seule fois par projet. L'IA t'en recommande une ; « oui » suffit.

## 4. Qui décide quoi

| Toi | L'IA, seule | Le relecteur |
|---|---|---|
| ce que fait l'application | le code et son organisation | la fusion |
| qui a le droit de faire quoi | les petits détails d'écran | |
| le style | les essais et leurs preuves | |
| les coûts, la mise en ligne | les mises à jour techniques, qu'elle propose | |

## 5. Comprendre l'essentiel

### Ce qui change tout de suite, et ce qui passe par Google

| Changement dans l'application mobile | Délai |
|---|---|
| Le menu et les droits | tout de suite, le serveur suffit |
| Les données et les textes venus du serveur | tout de suite |
| La forme d'une page prévue pour cela au briefing (A2UI) | tout de suite |
| La forme des autres pages | une nouvelle version |
| Photo, micro, scanner, position | toujours une nouvelle version |

Le site, lui, change dès qu'on le met en ligne.

### Quels téléphones

L'application Android demande **Android 11 ou plus récent**. C'est ton choix : cela couvre environ 88 % des téléphones Android du monde (chiffres de Google, octobre 2026). Quelqu'un qui a un téléphone plus ancien ne pourra pas l'installer. Avant une application pour un public précis, demande-toi quels téléphones ces personnes ont vraiment. Le site, lui, reste ouvert à tous.

### Un champ caché n'est pas un champ protégé

Tout ce que le téléphone a reçu peut être lu par une personne habile, même si l'écran ne le montre pas.

- **Pour le confort**, par exemple une plaque demandée seulement à ceux qui ont un véhicule : le serveur envoie le champ, l'écran le cache.
- **Pour un droit**, par exemple un montant réservé au chef : le serveur ne l'envoie pas du tout.

Au briefing, dis simplement : « seul le chef peut voir ce montant ».

### Un bouton peut dépendre de l'élément

Le serveur dit, pour chaque élément, ce que la personne peut faire dessus. La réservation de demain peut être annulée : son bouton « Annuler » apparaît. Celle d'hier ne le peut plus : elle n'a pas de bouton.

Le site et l'application lisent la même réponse, donc ils ne se contredisent jamais. Au briefing, dis simplement jusqu'à quand et par qui : « on peut annuler jusqu'à la veille, seulement sa propre réservation ».

### L'écran aide, le serveur décide

L'écran affiche un total ou une erreur aussitôt, pour aider. Le serveur refait toujours le calcul. C'est lui qui a raison.

### Un seul projet pour les trois côtés

Ton besoin, le site, l'application et le serveur vivent dans un même projet, avec un dossier chacun. Quand le serveur change, le site et l'application reçoivent le changement par une commande, jamais recopié à la main. GitHub vérifie seulement ce qui a été touché, et les trois côtés quand le changement les concerne tous.

Les personnes qui n'ont pas encore mis leur application à jour continuent de s'en servir. Si garder une ancienne version coûte trop cher, c'est toi qui décides de l'arrêter.

### Public ou privé, et pourquoi c'est toi qui colles la ligne

| | Public, gratuit | Privé, gratuit | Privé, offre Team |
|---|---|---|---|
| Qui peut lire le code | tout le monde | les personnes invitées | les personnes invitées |
| Les contrôles tournent | oui | oui, avec une limite par mois | oui, avec une limite plus haute |
| Une PR rouge est bloquée | **oui** | **non** | oui |
| L'accord du relecteur est obligatoire | **oui** | **non** | oui |
| Prix | 0 $ | 0 $ | 4 $ par personne et par mois |

Prix lus sur GitHub le 1er janvier 2027. Dans tous les cas, les données et les mots de passe ne sont jamais dans le code. Public si ton code peut être lu ; privé avec l'offre Team s'il doit rester secret.

Créer un dépôt et changer ses réglages engage ton compte. L'IA prépare donc la ligne, t'explique ce qu'elle fait, et c'est toi qui la colles, une seule fois par projet.

### L'IA choisit ses outils, l'atelier contrôle

Tu peux demander une bibliothèque par son nom, par exemple Tailwind, Material ou TanStack. L'IA te dit si elle est utile ou si elle répète quelque chose qui existe déjà, puis elle l'installe dans ton application. L'atelier vérifie la licence, les failles et la version.

Rien n'est interdit par principe. Une seule chose est exigée : quand tu retires un droit à quelqu'un, ses données disparaissent, même si l'outil en gardait une copie.

### Un moteur commun à toutes tes applications Android

Connexion, session, menu, droits et envois sont dans un moteur publié par l'atelier. Chaque application en déclare le numéro. Un défaut se corrige une fois, puis chaque application prend le nouveau numéro et passe par une nouvelle version chez Google. L'IA qui construit une application ne peut pas modifier ce moteur sans que cela se voie.

### Quand le réseau coupe

La personne garde sa page et ce qu'elle a écrit, et l'application la prévient. Seul le serveur peut retirer un droit ou fermer sa session.

### Natif, officiel, puis le reste

L'IA prend d'abord ce que le téléphone ou le navigateur sait déjà faire, puis l'outil officiel, puis un outil d'une autre entreprise. Pour ce dernier, elle doit te montrer pourquoi les deux premiers ne suffisent pas, et comment s'en passer plus tard.

Dans l'application mobile, l'ordre est strict :

1. **Natif**, le choix par défaut. Les données, les textes venus du serveur, le menu et les droits y changent déjà sans passer par Google.
2. **A2UI**, l'outil de Google, seulement si la forme d'une page doit changer sans passer par Google. Il dessine avec les mêmes composants natifs.
3. **DivKit**, d'une autre entreprise, seulement si les deux premiers ne savent pas le faire. Le besoin est écrit, et l'outil s'enlève plus tard.

A2UI et DivKit sont **désactivés** par défaut : l'application ne les contient pas, elle reste plus légère. C'est ta réponse au briefing qui les active. Les ajouter ou les retirer ensuite demande une nouvelle version chez Google. Une fois activés, leurs pages changent sans Google.

## 6. Quand quelque chose ne va pas

| Ce que tu vois | Ce que tu demandes |
|---|---|
| Un bouton ou une page ne marche pas | « Trouve la vraie cause, puis prouve la réparation. » |
| Tu n'as pas compris une réponse | « Je n'ai pas compris, réexplique. » |
| Une PR a une croix rouge | « Pourquoi cette PR est-elle rouge ? » |
| Tu ne sais plus où on en est | « Où en est-on, et qu'attends-tu de moi ? » |
| Tu doutes d'une décision | « Attaque cette décision avant qu'on la construise. » |
| La même erreur revient | « Qu'est-ce qui nous a fait perdre du temps ? » |

Si l'IA dit que c'est fini, demande : « Montre-moi la preuve. » Un contrôle qui n'a pas tourné n'est pas une réussite.

## 7. Où en sont les ateliers

| Sujet | État |
|---|---|
| Web, mobile et serveur, chacun de son côté | prêts à construire |
| Menu et droits qui changent tout de suite | prêt, essayé sur le web et un téléphone simulé en même temps |
| Pages mobiles qui changent sans Google (A2UI) | prêt, essayé par toi sur un vrai téléphone, avec la lecture à voix haute |
| DivKit, pour ce que le natif et A2UI ne savent pas faire | prêt, désactivé par défaut ; pas encore essayé sur un vrai téléphone |
| Un seul projet pour les trois côtés | prêt, essayé sur un vrai dépôt GitHub : les bonnes PR passent, les mauvaises sont bloquées |
| Une application complète, des trois côtés, depuis un vrai briefing | pas encore essayée |
| Moteur commun aux applications Android | publié sur GitHub, version 0.1.0, essayé avec une application neuve |
| Plusieurs langues | prêt pour les textes du site et de l'application ; les textes du serveur, à construire au premier besoin |
| Photo, position, micro, scanner, notifications | **pas encore possible** : l'atelier refuse ces autorisations, un verrou à ouvrir si ton besoin en demande |
| Enregistrer sans réseau et envoyer plus tard | **pas encore possible** |
| Connexion avec un compte Google ; carte, vidéo ou paiement d'un autre site dans le tien | **pas encore possible** |
| Ajouter une bibliothèque, comme Tailwind ou Material | l'IA l'installe dans l'application ; prêt pour le mobile, porte en construction pour le site |
| Mettre en ligne le site, le serveur et l'application | jamais encore essayé |
| Application iPhone | non, l'atelier mobile fait seulement Android |

## 8. Les mots

| Mot | Ce qu'il veut dire |
|---|---|
| Briefing | la discussion où tu expliques ton besoin |
| `BESOIN.md` | le fichier qui garde ce que tu as demandé et ton oui |
| Skill | une méthode écrite que l'IA suit |
| PR | une proposition de changement, à relire avant de l'accepter |
| Fusionner | accepter une PR, elle entre dans le projet |
| Contrôle, ou CI | les essais que GitHub joue tout seul sur chaque PR |
| Backend, service | le serveur : il garde les données et décide des droits |
| Natif | fait avec les outils du téléphone lui-même |
| Nouvelle version | l'application est refabriquée, envoyée chez Google, puis chaque personne la met à jour |

## 9. Ce qui a changé pour toi

| Date | Nouveauté |
|---|---|
| 1er janvier 2027 | Tu peux demander une bibliothèque par son nom. L'IA l'installe, l'atelier contrôle. |
| 1er janvier 2027 | Ton guide dit aussi ce que les ateliers ne savent pas encore faire. |
| 1er janvier 2027 | Le briefing te demande les langues de l'application. |
| 1er janvier 2027 | Les contrôles du projet sont essayés sur un vrai GitHub. Une IA ne peut pas affaiblir un contrôle pour faire passer son travail. |
| 1er janvier 2027 | Ton guide dit comment le projet arrive sur GitHub, et le briefing te demande s'il sera public ou privé. |
| 1er janvier 2027 | Les applications Android partagent un moteur publié. Une correction se fait une seule fois. |
| 1er janvier 2027 | Une seule commande crée le projet avec le site, l'application et le serveur. Dis : « crée le projet à partir de mon besoin ». |
| 1er janvier 2027 | L'application prévient toujours la personne : pas de réseau, demande refusée, droit retiré. Tes essais l'ont demandé. |
| 1er janvier 2027 | Le briefing te demande si des pages doivent changer sans Google, et si un formulaire doit réagir pendant qu'on écrit. |
| 1er janvier 2027 | Une page mobile prévue pour cela peut changer sans passer par Google. |
| 31 décembre 2026 | L'application mobile demande Android 11 ou plus récent. |
| 31 décembre 2026 | Le site, l'application et le serveur vivront dans un seul projet, un dossier chacun. |
| 31 décembre 2026 | Le serveur dit, pour chaque élément, ce que la personne peut faire dessus. |
| 31 décembre 2026 | L'atelier du serveur s'appelle `atelier-server`. |
| 31 décembre 2026 | L'atelier ne crée plus de serveur Laravel. |
| 31 décembre 2026 | Un droit retiré disparaît tout de suite du site et du téléphone. |
| 31 décembre 2026 | Le briefing pose toutes les questions sur le téléphone et sur les trois côtés. |
| 31 décembre 2026 | Règle écrite pour l'IA : le serveur n'envoie pas une donnée réservée à ceux qui n'y ont pas droit. |
| 31 décembre 2026 | L'atelier front s'appelle atelier web. |
