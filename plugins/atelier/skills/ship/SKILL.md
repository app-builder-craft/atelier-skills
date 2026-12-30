---
name: ship
description: Préparer une version, sa mise en service, sa surveillance et son retour arrière. À employer pour une livraison ou pour fiabiliser sa chaîne.
---

# Livrer une version

Lis d'abord les [règles communes](../../REGLES.md) : elles l'emportent.

Prépare la mise en service d'une version et le moyen de revenir en arrière.
Le propriétaire doit pouvoir décider de lancer, de poursuivre ou d'arrêter la livraison.

| Situation | Quoi faire |
|---|---|
| La chaîne de livraison est à créer, modifier ou éprouver. | Lis [controles-automatiques.md](controles-automatiques.md). |
| Il manque un journal, une mesure, une trace ou une alerte. | Lis [journaux-et-alertes.md](journaux-et-alertes.md). |
| Une étape exige un geste humain. | Lis [reglages-manuels.md](reglages-manuels.md). |
| Première livraison, migration, retour difficile ou budget d'erreurs. | Lis [retour.md](retour.md). |

## 1. Nomme la version

Relève le dépôt, le commit candidat, l'artefact et les plateformes visées. Note la version qui tourne déjà.

Si la PR attend encore sa relecture, passe par `pr`. Vérifie le motif des petits changements et les contrôles du commit à relire.

Suis la convention de version du projet. En versionnement sémantique, vérifie d'abord ce que les utilisateurs ou les autres logiciels attendent de l'interface publique.

- Monte le majeur si le changement rompt ce contrat.
- Monte le mineur pour un ajout compatible.
- Monte le correctif pour une réparation compatible.

Fais correspondre le numéro, l'étiquette Git du commit et la version de l'artefact. Rédige le journal par effet visible pour les utilisateurs, dès le changement. Pour une rupture, indique qui doit migrer, comment et dans quel délai.

## 2. Répète avant de livrer

Pars des résultats attendus et des critères de fin du projet. En préproduction, joue le parcours critique avec les versions et réglages de la cible. Retrouve les preuves qui permettent d'autoriser la mise en service.

- Les contrôles du projet, la relecture et les essais de non-régression.
- Les vérifications de sécurité, de performance et d'accessibilité utiles à chaque plateforme.
- L'audit des dépendances, sur le fichier de verrouillage du commit candidat.
- Les réglages, la santé du service et les guides nécessaires à l'intervention.

Prépare un retour éprouvé par le chemin autorisé. Note le signal qui le déclenche, la personne qui décide, l'action, son délai et la preuve du rétablissement. Fais un essai hors production.

## 3. Observe chaque palier

Avant de commencer, vérifie l'approbation du commit. Fais valider les seuils, la durée d'observation et le trafic minimal. Commence par un groupe réduit si la plateforme le permet.

Compare chaque palier à la référence relevée avant le départ et au palier précédent. Par exemple, si davantage de demandes échouent dans le petit groupe et que le seuil convenu est franchi, garde le groupe à sa taille actuelle et enquête.

- Si les mesures restent dans les limites, avance au prochain palier autorisé.
- Si elles sont incertaines, suspends la progression et vérifie.
- En cas de seuil critique franchi ou de données menacées, prépare le retour et demande la décision humaine.

Applique les mises en service, les publications et les retours selon le mandat validé.

Dans la première heure, vérifie la version servie et joue un parcours critique. Regarde la santé du service, les nouvelles erreurs, la latence et les journaux. Garde le suivi prévu après le dernier palier.

## C'est fini quand

- Le commit, la version et l'artefact correspondent.
- Les preuves de préproduction et du retour sont disponibles.
- Chaque palier joué a un état et des mesures.
- Le propriétaire connaît la version en service ou les conditions restant à remplir avant de livrer.
