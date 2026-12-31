# Choisir un outil, et pouvoir le rendre

À lire avant d'ajouter une bibliothèque, un moteur ou un service extérieur, ou quand deux outils se recouvrent.

## L'ordre

1. **Le natif** de la plateforme.
2. **L'outil officiel** de la même plateforme.
3. **Un outil tiers existant**, pour ce que les deux premiers ne savent pas faire.

Ne fabrique pas un outil maison quand l'un des trois suffit. Si aucun ne suffit, montre au propriétaire le manque et son coût, puis attends sa réponse.

## Prouve chaque besoin, un par un

Écris la liste des besoins. Un outil tiers n'est pas choisi en bloc : il gagne chaque besoin séparément.

Pour chacun, vérifie dans cet ordre que le natif puis l'officiel ne suffisent vraiment pas :

- la documentation de la version installée ;
- le code publié et les demandes ouvertes, car la fonction peut exister ou arriver bientôt ;
- le plus petit essai possible avec l'outil officiel, joué pour de vrai.

« Je ne l'ai pas trouvé dans la documentation » n'est pas une preuve. Demande-toi aussi si le besoin est réel : une aide sous le champ remplace souvent un masque de saisie.

Relève ce que de grandes équipes utilisent pour le même besoin, et pour quoi exactement. Dis clairement quand tu n'as trouvé personne.

## Limite sa place

- Il vit dans une seule partie du projet. Les données, les droits, la session et la navigation ne le connaissent pas.
- Une page ou un module emploie un seul outil.
- À côté de chaque emploi, écris le besoin qui le justifie et ce qui permettra de s'en passer. Un contrôle refuse un emploi sans raison.
- Note sa licence, qui le tient, sa stabilité et son poids. Bloque sa version.

## Prépare son départ

- **Un essai par besoin** affirme que l'officiel ne le couvre pas encore. Rejoue ces essais à chaque nouvelle version. Le jour où l'un change, son message nomme les endroits à reprendre.
- Avant d'adopter l'outil, rends une fois un vrai emploi à l'outil officiel et mesure le travail.
- Garde l'ancienne forme pour les appareils pas encore à jour. Retire l'outil quand son dernier emploi a disparu.

## C'est fini quand

- Chaque besoin confié à l'outil tiers porte sa preuve, sa raison et sa condition de sortie.
- Le propriétaire connaît les besoins qui restent, le risque et le coût du retour.
