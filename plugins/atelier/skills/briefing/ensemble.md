# Faire marcher le web, le mobile et le service ensemble

À lire à chaque briefing. Ces questions se posent au départ, parce qu'y revenir coûte cher : une capacité du téléphone ajoutée après coup demande une nouvelle version, un passage par le magasin d'applications, puis une mise à jour chez chaque personne.

Pose-les toi-même, sans attendre que le propriétaire y pense. Chacune porte ta recommandation et sa raison. Regroupe-les dans le même tour. Écris seulement ce qu'il confirme.

## 1. Quels côtés ?

Web, mobile, service : lesquels sont dans ce projet, et qui utilise lequel. Un côté absent s'écrit dans « Ce que l'on ne fait pas ».

## 2. Que fait chaque côté, fonction par fonction ?

Remplis une ligne par fonction dans « Qui fait quoi, côté par côté ». Une case vide est une question, jamais un oubli : « rien » s'écrit.

Exemple, pour signaler une panne avec une photo.

| Fonction | Web | Mobile | Service |
|---|---|---|---|
| Signaler une panne | l'agent voit la photo et répond | le client prend la photo et l'envoie | garde la photo, prévient l'agent, refuse un autre client |

Vérifie ensuite que les trois colonnes se répondent :

- ce qu'un côté envoie, un autre le reçoit, le montre et en contrôle le droit ;
- le même mot, le même état et le même droit portent le même nom partout ;
- pour chaque action, sur quels éléments elle est permise et jusqu'à quand : « annuler, jusqu'à la veille, par celui qui a réservé » ;
- un champ caché par confort et un champ réservé à un droit sont distingués ([qui décide](../architect/service-et-ecrans.md)) ;
- un changement fait d'un côté se voit de l'autre : dis où, et en combien de temps ;
- quand un côté est en panne ou hors ligne, dis ce que la personne voit de l'autre.

## 3. Quelles capacités du téléphone ?

S'il y a une application mobile, passe **toute** la liste. Pour chaque ligne : oui, non, ou plus tard.

| Capacité | À décider si c'est oui |
|---|---|
| Photo, vidéo, choix d'un fichier | taille, nombre, durée de conservation, qui les voit |
| Position | une fois ou en continu, précision, écran fermé ou non |
| Micro | durée, écoute sur le web, conservation |
| Scanner un code | quels codes, que faire d'un code inconnu |
| Notifications | qui les déclenche, lesquelles, comment les couper |
| Travail sans réseau | quoi lire, quoi saisir, qui gagne si deux personnes ont modifié |
| Empreinte ou visage | pour ouvrir quoi, et le secours |
| Carte, appel, message, partage | vers quelle application |
| Bluetooth, NFC, contacts, agenda, imprimante | le besoin exact, sinon non |

L'application demande Android 11 ou plus récent. Demande quels téléphones ont les personnes visées ; si beaucoup en ont un plus ancien, dis-le avant de choisir le mobile.

Pour chaque oui, demande aussi : que se passe-t-il si la personne **refuse** l'autorisation ? Et complète la ligne de la fonction : ce que le service reçoit, ce que le web montre.

« Plus tard » est un vrai choix : l'ajout passera par une nouvelle version. N'ajoute jamais une autorisation « au cas où » : le magasin d'applications demande une fonction qui l'utilise.

## 4. Qu'est-ce qui doit pouvoir changer sans nouvelle version ?

Le menu, les droits, les données et les textes viennent du service : ils changent tout de suite, dans un écran natif. Pose seulement deux questions.

1. **Quelles pages doivent changer de forme sans passer par le magasin d'applications ?** S'il y en a une, A2UI est activé.
2. **Un de ces formulaires doit-il réagir pendant qu'on écrit ?** Un champ qui apparaît, un total, un numéro mis en forme. Si un bouton « Continuer » suffit, c'est non. Sinon, DivKit est activé.

Les deux s'activent dès la première version : plus tard, il en faudra une nouvelle. Écris les réponses dans « Décisions prises ». La connexion, les secrets et ce qui touche au téléphone restent natifs.

## 5. Quelle technologie pour chaque côté ?

Un choix par côté présent, une seule fois par projet. Lis dans le guide de chaque atelier ce qu'il couvre, et ne propose rien d'autre. Recommande d'après l'existant, l'hébergement et les personnes qui maintiendront. Si le projet existe déjà, reprends son choix sans reposer la question.

Le propriétaire répond « oui » ou choisit autrement. Écris-le dans « Décisions prises », avec sa raison.

## C'est fini quand

- Chaque fonction a ses cases remplies, « rien » compris.
- Chaque capacité du téléphone porte oui, non ou plus tard.
- Chaque côté présent a sa technologie.
- Tu as lu une fonction à voix haute d'un bout à l'autre, du geste sur le téléphone à ce que voit la personne sur le web, sans trou.
