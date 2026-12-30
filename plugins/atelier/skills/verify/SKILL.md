---
name: verify
description: Vérifier un parcours dans l’application qui tourne et garder la preuve. À employer pour essayer un parcours web, mobile ou backend, ou tenir à jour sa procédure.
---

# Verify

Lis d'abord les [règles communes](../../REGLES.md) : elles l'emportent.

Joue le parcours dans l'application qui tourne, comme le ferait son utilisateur.
À la fin, quelqu'un peut retrouver ton geste, le résultat obtenu et ce qui reste à vérifier.

| Situation | Quoi faire |
|---|---|
| Tu passes par une page web | [Jouer le geste dans le navigateur](navigateur.md) |
| Tu passes par le mobile, le service ou le terminal | [Choisir comment jouer et quoi garder](surfaces.md) |
| La cible est bloquée, partagée ou remplacée | [Vérifier la cible et reprendre](cible.md) |
| On te demande d'écrire ou de revoir la procédure | [Tenir la procédure à jour](procedure.md) |

## 1. Choisis le parcours

Pars des attentes du projet. Pour chaque parcours demandé, note :

- les entrées à essayer, par exemple un bouton et le raccourci qui ouvre le même écran.
- ce qui doit être prêt avant le premier geste.
- le résultat à observer et où le retrouver.

Cherche dans le projet les commandes, les outils et les données d'essai. Sépare ta session des autres avec les moyens du projet : un profil, un port ou un stockage d'essai.

Une capture réseau garde aussi les jetons et les mots de passe. Exclus-les avant de capturer, ou note seulement les faits.

## 2. Vérifie que tu es au bon endroit

Avant tout démarrage, regarde sans rien modifier quelle base et quel stockage l'application utilisera. Un démarrage peut lancer une migration, même sur un port à toi. Si d'autres personnes s'en servent et que tu ne peux pas t'isoler, arrête-toi.

Lance l'application. Prépare les migrations, les données et les droits nécessaires. Attends une réponse utile au parcours, par exemple une première lecture qui retrouve la donnée préparée.

Avant le premier geste, vérifie en lecture seule que c'est la bonne version et qu'elle est prête. Contrôle aussi le port, les droits et le stockage quand ils concernent le parcours. Recommence sur toute nouvelle instance et après une anomalie.

Un service peut répondre avant que ses données d'essai soient chargées. Vérifie la donnée dont le parcours a besoin.

## 3. Joue et note le résultat

Passe par l'entrée qu'utilise la personne ou le client du service. Retrouve-la par son libellé accessible, sa route ou un autre repère stable. Un appel interne qui contourne ce passage ne prouve pas le parcours.

Pour chaque entrée prévue, garde :

- l'état de départ et le geste ou la commande.
- ce qui apparaît, se lit ou revient dans la réponse.
- une seconde lecture ou l'effet externe si le geste change une valeur.

Exemple. Enregistre un nouveau titre, puis rouvre l'élément depuis la liste pour retrouver ce titre. Un message « Enregistré » ne suffit pas à montrer qu'il sera encore là en rouvrant.

Note tout parcours inaccessible avec la tentative et le prérequis précis. Si un mode d'essai est nécessaire, observe ce qu'il évite réellement. Par exemple, regarde si un fichier est créé même quand le mode est censé seulement afficher ce qu'il ferait.

## 4. Range les preuves et nettoie

Après chaque tentative, retire ce qu'elle a créé pour l'essai. Arrête les instances que tu as lancées quand elles ne servent plus. Relis les preuves à l'emplacement annoncé après le nettoyage.

## C'est fini quand

- Chaque entrée demandée a une preuve, ou une tentative avec un obstacle précis.
- On retrouve l'état de départ, le geste et son résultat dans chaque preuve.
- La session d'essai est nettoyée et les preuves restent lisibles.
