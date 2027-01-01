# Qui décide, entre le service et les écrans

À lire dès qu'un écran, web ou mobile, montre un menu, un droit, un champ sous condition ou un calcul.

## Tout vient du service

Le menu, les pages, les fonctions et les droits viennent du service. L'écran montre ce qu'il a reçu.

- Un bouton apparaît parce que le service a donné le droit, jamais parce que le code connaît un nom de rôle.
- N'invente ni bouton, ni menu, ni message. S'il manque quelque chose, demande.
- Le service revérifie chaque droit à chaque demande, même si l'écran a déjà caché le bouton.

## Ce que la personne peut faire sur un élément précis

Un droit général ne suffit pas toujours. « Peut annuler une réservation » ne dit pas si **celle-ci** s'annule encore : cela dépend de sa date, de son état, de son auteur.

**Le service envoie, avec chaque élément, la liste des actions permises à cette personne.** Exemple : `"actions": ["modifier", "annuler"]`.

- L'écran montre le bouton si l'action est dans la liste. Il ne recopie jamais la condition : ni date, ni état, ni auteur.
- Les noms sont ceux des droits du menu, les mêmes sur le web, le mobile et dans le contrat.
- Une liste absente du contrat est un manque à signaler, pas une condition à deviner.
- Au moment du geste, le service refait le calcul. S'il refuse parce que l'élément a changé, relis l'élément.
- Une action impossible est cachée. Si la personne doit comprendre pourquoi, le besoin le dit et le service envoie la raison.

Google Drive fait de même : chaque fichier arrive avec ce que l'on peut en faire.

## Un champ qui dépend d'une condition

**Un champ caché n'est pas un champ protégé.** Tout ce que l'appareil a reçu peut être lu, affiché ou non. Pose donc une seule question : cache-t-on pour le confort, ou pour un droit ?

| | Pour le confort | Pour un droit |
|---|---|---|
| Exemple | « As-tu un véhicule ? » fait apparaître la plaque | un champ réservé au chef |
| Ce que le service envoie | toute la page, avec la règle d'affichage | ni le champ, ni sa valeur, à qui n'y a pas droit |
| Qui applique la condition | l'écran, tout de suite, même sans réseau | le service |

Tant que la condition n'est pas remplie, le champ de confort est absent de l'écran : il ne prend aucune place et le lecteur d'écran ne l'annonce pas.

À l'envoi, le service applique la même condition d'après la réponse reçue. Il exige le champ quand la condition est remplie, et n'en tient pas compte sinon.

## Un calcul ou une comparaison

L'écran calcule pour aider : un total, une date trop tôt, un texte trop court. Le service refait le calcul et décide. Après l'envoi, montre la valeur du service.

## Un droit ou un menu qui change

- Le service signale « relis », sans aucune donnée. L'écran relit ensuite sa session.
- Seul le service retire un droit, par un refus d'identité ou par une nouvelle réponse. Une panne ou une coupure garde la session, la page et la saisie.
- Une page retirée est quittée après avoir laissé l'écran garder un brouillon.
- Une réponse en retard d'une ancienne session est ignorée.

## Plusieurs langues

Les textes de l'écran vivent dans l'application, un fichier par langue. Ceux du service doivent suivre la même langue : menu, raison d'un refus, pages publiées, courriels. L'écran annonce sa langue avec `Accept-Language` et le service répond dans la plus proche. Un droit, un code ou un identifiant ne se traduit jamais.

Le moteur mobile n'envoie pas encore cette langue. Si le besoin en demande deux, ajoute-la d'abord dans `atelier-mobile`.

## Une application pas encore à jour

Un téléphone peut garder une ancienne version pendant des mois. L'application annonce ce qu'elle sait lire et le service choisit la réponse. Ajoute sans casser. Retire une ancienne forme quand plus aucun appareil ne s'en sert.

## Les essais à prévoir

- Sans le droit, la **réponse du service** ne contient ni le champ ni sa valeur. Regarde la réponse, pas l'écran.
- La condition est fausse, puis vraie, puis fausse de nouveau.
- Deux éléments côte à côte, un seul permet l'action. Puis l'élément change entre l'affichage et le geste : le service refuse, l'écran relit.
- Un total modifié à la main est refusé ou corrigé par le service.
- Le réseau coupe pendant la saisie : le texte reste.
