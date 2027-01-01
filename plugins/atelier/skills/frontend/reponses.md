# Ne jamais laisser la personne sans réponse

À lire pour tout écran qui lit ou qui envoie, sur le web comme sur le téléphone. Ces règles viennent d'un essai du propriétaire sur son vrai téléphone : tous les essais automatiques étaient verts.

## Les moments à prévoir

| Moment | Ce que la personne doit comprendre |
|---|---|
| La page arrive | on attend, ce n'est pas bloqué |
| Pas de connexion, page déjà lue | elle lit la dernière version, sa saisie est gardée |
| Pas de connexion, page jamais lue | la page s'ouvrira quand la connexion reviendra |
| L'appui n'est pas parti | rien n'a été envoyé, c'est sûr |
| L'appui est parti, sans réponse | on ne sait pas si c'est passé, et comment le vérifier |
| Le service refuse une valeur | laquelle, et pourquoi |
| Un droit est retiré | ce qu'elle ne peut plus faire, et ce qu'elle peut encore faire |

Les mots se décident au briefing ou avec le propriétaire. Ne reprends pas ceux d'un exemple sans les montrer.

## Les règles

- **Une erreur, une explication.** Quand la raison est écrite sous le champ, n'ajoute pas de message en haut. Le lecteur d'écran, lui, doit l'annoncer sans que la personne la cherche.
- **Un refus garde la page et le texte.** « Cette valeur n'existe pas » et « cette page n'existe pas » sont deux réponses différentes du service.
- **Ne dis « rien n'a été envoyé » que si c'est certain.** Dans le doute, dis que l'issue est inconnue.
- **Un message s'efface quand il n'est plus vrai**, par exemple quand la connexion revient.
- **Une erreur se remarque** : pas seulement par sa couleur, ni par un petit texte de la même couleur que le reste.
- **Un échec répété est annoncé à chaque fois**, même si le texte à l'écran ne change pas.
- **« En cours » n'apparaît que si l'attente dure**, environ une seconde. Sinon il clignote et déplace la page. Le second appui, lui, est bloqué tout de suite. [Android](https://developer.android.com/reference/androidx/core/widget/ContentLoadingProgressBar) · [temps de réponse](https://www.nngroup.com/articles/response-times-3-important-limits/)

## Les essais

- Une valeur **inventée**, pas seulement un champ vide.
- Une coupure avant l'ouverture, pendant la lecture, avant l'appui, pendant l'envoi, juste après l'écriture. Compte les lignes en base.
- Une vraie coupure : ferme les connexions ouvertes, sinon l'essai ment.
- Le lecteur d'écran actif, en écoutant ce qu'il dit tout seul.
- Un vrai téléphone, dans les mains de quelqu'un qui n'a pas écrit l'application.
