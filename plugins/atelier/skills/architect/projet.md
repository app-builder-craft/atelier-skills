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

## Quand le service change

1. Le service exporte son contrat OpenAPI. C'est la seule source.
2. Le site et l'application le reçoivent par une commande. Ne recopie jamais un contrat à la main, et ne corrige pas une copie.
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

La création dans un seul projet se construit encore dans l'atelier web. S'il refuse un dossier, ne déplace pas de fichiers pour passer : dis-le.
