# Définir un contrat d'API et préparer les reprises

À lire pour un contrat d'API, ou pour toute opération qui peut être répétée, interrompue ou relancée après un arrêt. Pour une commande locale sans API, va à la partie sur la reprise.

## Définir le contrat avant le code

Nomme les opérations d'après les ressources et les usages du projet. Décris ce que l'appelant doit connaître.

- Les types des entrées et des sorties.
- Les champs facultatifs et ceux produits par le serveur.
- Les erreurs possibles.

Pour les listes qui peuvent grandir, fixe pagination, filtres et ordre. Pour une mise à jour partielle, précise le sens d'un champ absent.

Si des variantes de réponse existent, donne à chacune un type et un signe explicite pour la reconnaître. Distingue dans les types les identifiants qui ne doivent pas se mélanger.

Pour HTTP, tiens le contrat OpenAPI et le format d'erreur du projet. S'il n'y en a pas, utilise un format cohérent, par exemple RFC 9457, avec un statut, un code utile à l'appelant et un message sûr.

Distingue donnée invalide, absence, refus de droit, conflit et panne. Évite d'exposer les détails internes.

Indique qui peut agir, sur quelle donnée, et quand revérifier ce droit.

Fais évoluer le contrat par ajouts compatibles et facultatifs. Vérifie les usages réels, même si l'ordre, le délai ou l'erreur dont un client dépend ne sont pas documentés. Prépare le retrait d'un comportement avec les clients concernés et vise le retour à un seul contrat.

## Décider ce qu'un nouvel appel fait

Pour chaque opération qui écrit, dis si elle peut être rejouée. Quand la même intention se reconnaît par une contrainte d'unicité métier suffisante, appuie-toi sur celle-ci.

Si une clé est nécessaire, l'appelant ou l'événement d'origine la crée une fois par intention et la réutilise à chaque tentative. Réserve la clé en une opération atomique avec unicité dans le stockage.

Compare aussi le contenu. La même clé avec un contenu différent doit échouer explicitement.

Définis la réponse quand la première demande est en cours.

- Renvoyer un conflit.
- Attendre un temps défini.
- Renvoyer un état « en cours » que l'appelant peut consulter.

Rejoue le résultat final déjà enregistré pour la même intention, y compris un refus définitif. Garde la clé jusqu'à la dernière réémission possible, y compris après remise en circulation d'un message mis de côté.

## Reprendre après un arrêt

Lis l'état réel, compare-le à l'état voulu et applique seulement l'écart. Avant un effet externe, garde une trace durable de l'intention.

Un délai dépassé laisse le résultat inconnu. Cherche si l'effet a eu lieu avant de relancer. Si tu ne peux pas le savoir, ne relance pas, sauf si le destinataire garantit qu'il n'agira pas deux fois. Remets les données incomplètes dans l'état attendu.

Prévois comment reconnaître un verrou abandonné, un fichier temporaire périmé ou un travail déjà pris. Pour publier un fichier complet, écris dans un fichier temporaire puis renomme-le.

Prévois un essai pour chacun de ces cas.

- Deux appels identiques joués l'un après l'autre, puis simultanément.
- La même clé avec un contenu différent.
- Un appel sans droit.
- Une interruption à chaque étape qui écrit.

Observe la réponse et vérifie les données enregistrées, même en cas de refus. Si une opération reste dangereuse à rejouer, écris cette limite dans le contrat.
