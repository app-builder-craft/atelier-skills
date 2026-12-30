---
name: orchestrate
description: Choisir le bon skill et répartir le travail entre agents. À employer pour s’orienter, coordonner des tâches liées ou reprendre un chantier.
---

# Choisir et répartir le travail

Lis d'abord les [règles communes](../../REGLES.md) : elles l'emportent.

Choisis le skill qui répond à la situation et répartis les tâches qui peuvent avancer.
Le propriétaire doit voir la prochaine action, qui s'en charge et ce qui manque.

| Situation particulière | Quoi faire |
|---|---|
| Il faut régler les rôles, les modèles ou le guide du dépôt. | Lis [reglages.md](reglages.md). |
| Plusieurs agents mesurent ou essaient la même chose. | Lis [essais.md](essais.md). |
| Le travail dure, s'arrête ou change de mains. | Lis [reprise.md](reprise.md). |

## 1. Choisis le prochain geste

Reformule le but, le plus petit résultat qui y répond et sa preuve. Lis le skill retenu. Pour un conseil, explique le choix avec un exemple de demande et arrête-toi.

| Situation | Skill |
|---|---|
| « Que doit faire l'application ? » | `briefing` |
| Découper un besoin confirmé. | `plan` |
| Essayer une idée vite. | `prototype` |
| Définir données, modules ou échanges. | `architect` |
| Comparer et éprouver des solutions. | `challenge` |
| Construire un changement défini. | `implement` |
| Construire un écran web. | `frontend` |
| Ranger le code à comportement égal. | `refactor` |
| Jouer un parcours et garder la preuve. | `verify` |
| Faire relire un diff. | `review` |
| Expliquer une panne, une lenteur ou une trace. | `diagnose` |
| Prévenir une erreur qui revient. | `retro` |
| Préparer ou suivre une PR. | `pr` |
| Livrer une version, régler la chaîne ou les alertes. | `ship` |
| Classer des signalements. | `triage` |
| Automatiser une routine. | `automate` |
| Passer le relais. | `handoff` |
| Essayer une meilleure consigne d'IA. | `prompt` |
| Éclaircir un message, un mécanisme ou un choix. | `explain` |
| Vérifier un fait dans la documentation officielle. | `research` |
| Résumer l'état et les décisions ouvertes. | `recap` |
| Rédiger ou relire un guide ou une décision. | `write` |
| Choisir la suite ou répartir le travail. | `orchestrate` |

Pour une demande d'exécution, applique le skill à l'étape utile. Pour une correction ciblée, enchaîne diagnostic, correction minimale et preuve sur le même cas. Si la carte ne couvre pas la demande, indique le besoin, le geste possible et ce qui reste sans méthode.

## 2. Évite les écritures qui se croisent

Donne une copie et un responsable par tâche. Sépare aussi les branches, clés, fichiers d'état et sorties. Assemble les résultats à la lecture.

Deux agents écrivent dans `etat.json`, l'un le statut et l'autre une mesure. Ils peuvent perdre une écriture même dans des champs différents. Donne à chacun son fichier, puis lis les deux résultats ensemble.

Si l'écriture commune est indispensable, impose un seul écrivain, des phases successives ou un verrou réel.

## 3. Lance les tâches prêtes

Donne à chaque agent autorisé les références qu'il doit lire.

- Le besoin confirmé et les limites de sa tâche.
- Le commit dont il part.
- La preuve qu'il doit rendre.

Dès que le dernier prérequis est vérifié et intégré par la personne si nécessaire, lance la tâche libérée sur la base vérifiée.

Garde les pièces longues à part et transmets leur lien avec un résultat court. Borne les fichiers et les échanges par phase.

Quand les changements sont réunis, rejoue le parcours complet et fais relire l'ensemble avec `review`. Deux tâches justes séparément peuvent se contredire.

## C'est fini quand

- Le skill retenu correspond au résultat demandé.
- Les tâches ont un responsable, une copie et une preuve attendue.
- Le bilan donne une preuve ou un blocage par tâche et signale les relectures indépendantes impossibles et les tâches à débloquer.
