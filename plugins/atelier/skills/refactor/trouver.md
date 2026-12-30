# Trouver où agir

## Partir d'une gêne qui revient

Pars du point donné par le propriétaire. S'il manque, lis l'historique récent et repère les endroits qu'on retouche souvent ou ensemble. Si les changements sont dispersés, élargis la lecture.

Consulte les mots et les décisions du projet. Quand une autre lecture est prévue, confie-lui un mandat de lecture seule sur ce périmètre.

Suis un usage concret de l'entrée au résultat. Repère les règles qui obligent à sauter de fichier en fichier, les interfaces presque aussi compliquées que ce qu'elles cachent et les détails qui passent d'un module à l'autre.

Regarde si les essais protègent la règle et la façon dont elle est appelée. Une fonction pure bien éprouvée peut cacher un raccord jamais essayé.

Pour un relais suspect, imagine sa suppression et regarde si elle concentre le travail ou si elle le reporte chez tous les appelants. Deux usages ou adaptations réels peuvent justifier une séparation.

## Montrer ce qu'une retouche ferait gagner

Pour chaque piste, donne les fichiers en jeu, la gêne observée, le déplacement envisagé et le gain que l'on pourra constater. Par exemple, montre que la règle serait écrite à un seul endroit et essayée via une interface commune. Fais un petit schéma avant et après si les appels ou les dépendances expliquent la gêne.

Signale les pistes incertaines et recommande celle à traiter en premier, avec sa raison.

Si une piste contredit une décision consignée, cite-la et montre la gêne actuelle qui justifierait de la rouvrir.

Quand le mandat s'arrête au diagnostic, présente les pistes avant de dessiner la nouvelle interface. Une fois la piste retenue, précise les dépendances, les appels à conserver et les essais qui prouveront le résultat. Si l'interface reste à choisir, poursuis avec `architect`.

Si un refus repose sur une contrainte durable qu'un prochain lecteur ne pourrait deviner, propose d'en consigner le motif à l'endroit prévu.
