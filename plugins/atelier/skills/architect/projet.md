# Un projet, trois côtés

À lire quand tu crées un projet, que tu y ajoutes un côté, ou qu'un changement du service touche un écran.

## Où vit chaque chose

```text
mon-projet/
  BESOIN.md   un seul besoin confirmé, pour les trois côtés
  AGENTS.md   par où commencer, puis le guide de chaque dossier
  web/        le site
  mobile/     l'application Android
  serveur/    le service, qui exporte le contrat
```

- Un seul dépôt Git. Un côté absent n'a pas de dossier.
- Ces trois noms ne changent pas, même si l'application change de nom.
- Chaque côté se construit et se vérifie depuis son dossier, avec ses propres outils. Rien à installer à la racine : corriger le mobile ne demande pas les outils du web.
- Lis le besoin et le guide de la racine, puis seulement le guide du dossier que tu modifies.

## Créer le projet

Seulement après le oui du propriétaire dans `BESOIN.md`.

1. Dépose `BESOIN.md` seul dans un dossier neuf.
2. Depuis `atelier-web`, lance `./projet init` avec les choix de « Décisions prises » : site, serveur, nom, relecteur, dépôt GitHub. Ne pose pas de question technique au propriétaire.
3. Lis le plan affiché, puis relance la même commande avec ce plan.
4. Règle les pages qui changent sans Google d'après « Décisions prises », dans `mobile/`. Rien d'écrit : laisse-les désactivées.
5. Mets le projet sur GitHub, avec le propriétaire, comme ci-dessous.

Le détail des options est dans `docs/agents/projet-reuni.md` d'`atelier-web`. Lis-le, ne le devine pas.

Après la création, `./essayer` ouvre le site et le serveur ensemble sur le poste. Avec `--mobile`, il ajoute un téléphone simulé.

## Mettre le projet sur GitHub

Le propriétaire seul crée un dépôt et change ses réglages. Donne-lui **une ligne à coller**, qui lance un fichier que tu as préparé, et dis en mots simples ce qu'elle fait.

1. Vérifie toi-même ce qui va partir, sur toutes les branches : aucun secret, aucune donnée réelle, aucune adresse personnelle, aucun chemin du poste.
2. Première ligne : créer le dépôt avec `gh repo create`, public ou privé selon « Décisions prises », envoyer `main`, donner le droit d'écrire au relecteur.
3. Ouvre une première PR, pour que `garde` et `Projet` tournent une fois.
4. Deuxième ligne : protéger `main`, depuis `atelier-web`, avec `bun run protect:main --projet <organisation>/<dépôt>`. Regarde d'abord le résultat de `--dry-run`.
5. Relis les réglages sur GitHub. Ne dis pas « protégé » avant.

GitHub ne protège un dépôt privé qu'avec une [offre payante](https://docs.github.com/en/get-started/learning-about-github/githubs-plans). Dis-le au briefing, pas le jour de la création.

## Le moteur mobile

C'est une bibliothèque : `mobile/` déclare son numéro. Ne le copie pas et ne le modifie pas depuis l'application. Un défaut se corrige dans `atelier-mobile`, qui publie un nouveau numéro. Lance ensuite `./actualiser-atelier <numéro>` puis `./verifier` dans `mobile/`.

## Quand le service change

1. Le service exporte son contrat OpenAPI. C'est la seule source.
2. Le site et l'application le reçoivent par `./synchroniser`. Ne recopie jamais un contrat à la main, et ne corrige pas une copie. `./synchroniser --verifier` dit si tout est à jour.
3. Regarde ce que le changement casse sur **les deux** écrans, puis corrige-les dans la même suite de travail.
4. Pense aux téléphones pas encore à jour. Garde le contrat de chaque version Android publiée et compare-le à chaque PR. Une forme déjà utilisée reste servie ; seul le propriétaire décide de la retirer.

Un ordre de liste ou un sens qui change peut casser un ancien téléphone sans rien changer au contrat. Donne-lui un essai.

## Quels contrôles rejouer

Git donne la liste des fichiers changés. C'est suffisant.

| Ce qui a changé | Ce qui est rejoué |
|---|---|
| des fichiers d'un seul côté | ce côté |
| le contrat, `BESOIN.md`, une règle commune, ou un fichier hors des trois dossiers | les trois côtés |
| la liste est illisible | rien ne passe |

Nx sert dans `web/`, où il range les modules du site. Il ne pilote pas les autres côtés : mesuré sur un projet d'essai, il choisit les mêmes ou davantage, ne voit pas `BESOIN.md` et oblige à installer les outils du web partout.

Une PR ne change pas à la fois un contrôle et ce qu'il contrôle.

## Si un atelier refuse

Ne déplace pas de fichiers et ne modifie pas un contrôle pour passer. Lis la raison, corrige la cause. Si c'est l'atelier qui a tort, dis-le et répare l'atelier.
