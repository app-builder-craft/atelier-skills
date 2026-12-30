# L'essai qui échoue d'abord

## Choisis où observer

Repars du résultat que le besoin décrit et du vocabulaire du projet. Prends le point d'entrée existant le plus étroit qui montre ce résultat.

Si aucun point d'observation n'a été convenu et que le choix change ce que l'on pourra prouver, propose le point d'entrée avec ce qu'il couvre et ce qu'il laisse hors de portée.

- Pour un calcul pur, un essai unitaire suffit si ses entrées et sa sortie expriment toute la règle.
- Pour un contrat entre parties, lance les parties concernées avec les ressources d'essai du projet. Pour prouver une annulation de transaction ou un arrêt de processus, provoque l'événement réel.
- Pour un parcours critique, joue les gestes dans l'application qui tourne. Choisis le niveau selon ce qu'il faut réellement démarrer, le coût et la fiabilité du résultat.

## Écris une preuve qui résiste au changement

Donne à chaque essai un nom qui décrit le comportement et sa condition. Prépare un cas indépendant, déclenche un geste et vérifie un effet précis. Par exemple, pour les valeurs 10 et 5, attends 15 sans reprendre le calcul testé.

Fais ressortir les valeurs utiles dans l'essai, même si elles se répètent. Isole et nettoie l'état de chaque cas, attends le résultat des opérations asynchrones et préfère un signal stable à un délai fixe.

Une capture de référence doit porter sur le détail à vérifier. Ferme les ressources lancées pour l'essai et vérifie ce nettoyage.

Éprouve deux changements. Une valeur fausse ou un effet oublié ou doublé doit faire échouer l'essai. Un changement interne qui préserve tous les effets observables doit le laisser passer.

Écarte les assertions faites sur des données préparées par l'essai et les vérifications d'appels internes. Pour un refus, vérifie le code ou le type d'erreur prévu par le contrat.

Associe l'absence d'effet à un cas comparable où l'effet se produit. Si le contrat exige de relire l'état stocké, fais aussi cette lecture après succès et après refus.

Préfère les parties réelles et les outils d'essai du projet. S'il faut un double, place-le à la frontière, limite-le à l'opération nécessaire et règle ses réponses et erreurs sur le contrat réel. Fais fournir cette dépendance par l'appelant si cela suffit pour l'isoler.

Les contrôles imposés restent dus, même quand un autre essai coûte moins cher.

## Passe le relais quand les rôles sont séparés

L'auteur des essais fixe les cas depuis le contrat, sans partir de la solution. Il lance l'essai et constate l'échec avant tout changement de code. Il transmet le point d'entrée, les préconditions, les attendus, la commande et le résultat de départ.

Le responsable garde les fautes surprises pour le contrôle prévu.

L'auteur du code rejoue les essais de référence sur la même version, puis les fait passer. S'il conteste un attendu, il le signale au responsable, qui tranche avant toute révision des essais.

Avance par comportement complet avec ces relais, en respectant le lot d'attentes gelé si le projet en prévoit un.

## Si l'automatisation initiale est impraticable

Si un nouvel essai demanderait une infrastructure disproportionnée ou un montage fragile, et que le projet le permet, garde le plus petit contrôle rejouable qui montre le défaut. Une commande, un geste consigné ou une comparaison ciblée peuvent suffire. Rejoue-le après le changement et explique le choix de cette preuve.

Si l'échec initial reste impossible à montrer, indique la cause et ce que la preuve de remplacement couvre. Pour un changement sans effet sur le comportement, contrôle directement ce qui change.

Fais les essais ciblés au fil des changements et lance la suite complète selon le guide, ou à la fin si le guide ne précise rien. Si elle est prévue ailleurs, indique où, pourquoi et quels contrôles ont déjà tourné. Vérifie la couverture si le projet la suit.
