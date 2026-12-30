# Journaux et alertes

## 1. Pose les questions

Avant d'instrumenter, formule deux à quatre questions sur le fonctionnement réel. Par exemple, combien de tâches terminent au premier essai ? Où se perd le temps quand une tâche échoue ?

Fais correspondre chaque signal à une question.

- Une mesure donne une fréquence ou une durée.
- Une trace montre l'étape qui échoue ou prend du temps.
- Le journal aide à comprendre un cas précis.

## 2. Suis une exécution

Donne aux événements un nom stable, des champs structurés et un niveau cohérent. Réserve le détail de diagnostic aux environnements prévus. Ajoute des étapes de trace quand elles aident à situer le travail, avec les outils du projet.

À l'entrée, fixe l'identifiant de suivi et le nom du point de départ. Par exemple, indique si le travail vient d'un horaire, d'une relance ou d'une commande manuelle. Transporte les deux dans les appels et dans les messages de file.

Choisis les champs à conserver un par un. Écarte les corps de requête, les en-têtes d'accès et les données personnelles.

## 3. Mesure et décide quand prévenir

Pour les entrées et dépendances critiques, suis le débit, les erreurs et la distribution des durées. Lis les percentiles pour repérer les lenteurs qui disparaissent dans une moyenne. Pour les ressources, suis l'utilisation, la saturation et les erreurs.

Limite les valeurs des étiquettes à un petit ensemble connu, par exemple une route sans identifiant et une famille de statuts. Échantillonne les traces et conserve celles des erreurs si le service le permet.

Alerte sur un symptôme qui appelle une action, par exemple une attente de plus en plus longue. Mets les causes possibles dans le tableau de bord. Justifie le seuil et sa durée par l'objectif de service ou l'historique et distingue intervention immédiate et travail à planifier.

Relie chaque alerte à une note qui indique ce qu'elle signifie, la première vérification et qui prévenir. Mets cette note à jour après un incident qui a révélé une lacune.

## 4. Vérifie les signaux

Sur un environnement d'essai, produis du trafic et un échec.

- Retrouve l'échec dans les journaux par son identifiant.
- Contrôle les valeurs des mesures.
- Suis une trace complète avec son point de départ.

Fais partir chaque alerte nouvelle et vérifie sa réception ainsi que son lien. Dis ce que l'on peut diagnostiquer avec les seuls signaux disponibles.
