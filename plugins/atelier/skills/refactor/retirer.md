# Retirer une ancienne fonction

## Décider entre retrait groupé et transition

Inventorie les appelants, les versions encore utilisées, les scripts et les références. Mesure l'usage réel avec les journaux ou compteurs disponibles sur une période représentative, y compris les appels rares. Cherche les effets sur lesquels des appelants comptent, même s'ils sont peu documentés.

Compare la valeur propre de l'ancien chemin, le coût de son maintien et celui de la migration. Si le remplacement ne couvre pas encore les usages critiques, éprouve-le d'abord. Donne un responsable au maintien ou à la migration tant qu'il reste des usages.

Migre les appelants et retire l'interface dans le même lot quand ces trois conditions sont réunies :

- aucun utilisateur externe ne dépend de l'interface.
- tous les appelants peuvent basculer ensemble.
- le retrait simplifie le code dans le cadre du travail autorisé.

## Faire la transition quand des versions coexistent

Prépare une alternative éprouvée sur les usages réels. Prévois un avis avec la raison, les étapes, les exemples et le moyen de vérifier la migration. Aide les consommateurs à basculer.

Garde une échéance indicative si l'ancien chemin reste viable, et propose une date ferme avec outils et accompagnement si le risque ou le coût impose le retrait.

Migre par appelant ou par groupe, éprouve le contrat et mesure l'usage résiduel avant d'élargir. Selon le risque, garde temporairement un adaptateur, un réglage de bascule ou une répartition progressive des appels. Prévois le retour en arrière avant de basculer.

Quand les mesures et l'inventaire montrent qu'aucun appelant ne dépend encore de l'ancien chemin, retire-le dans un changement dédié. Retire aussi les références, l'avis et la configuration obsolètes. Fais réviser séparément les essais gelés par leur responsable et conserve la preuve des comportements qui font toujours partie du contrat.

## Si les données doivent changer

Quand plusieurs versions tournent ensemble, ajoute la nouvelle forme à côté de l'ancienne pour qu'elles restent utilisables par le code déployé. Pour renommer un champ stocké, ajoute le nouveau champ facultatif, fais écrire les deux formes, puis recopie les anciennes valeurs par lots limités. Assure-toi que les écrivains actifs alimentent la copie ou que leurs changements sont rattrapés.

Si un gros index est nécessaire, utilise la méthode du projet qui laisse les écritures passer.

Contrôle l'intégrité de la copie, bascule les lectures en gardant la double écriture et observe le résultat.

Arrête les écritures dans l'ancienne forme quand ses lecteurs ont disparu. Lève d'abord toute contrainte de présence qui bloquerait les nouvelles écritures. Retire l'ancienne forme lors d'une livraison ultérieure, après la disparition de ses références.

Éprouve le retour arrière à chaque étape.

Recréer une colonne rétablit sa structure. Pour retrouver son contenu, sauvegarde ce que le retrait efface et essaie de le restaurer avant le retrait. Vérifie aussi comment récupérer les écritures arrivées depuis la bascule.
