# Skills des ateliers

**Tu es le propriétaire ? Commence par [ton guide](GUIDE.md).**

Les méthodes de travail communes aux ateliers web, mobile et backend. Chacune tient en une page et ouvre une annexe seulement quand il le faut. Les [règles communes](plugins/atelier/REGLES.md) l’emportent sur chaque texte.

## Installer

Dans Claude Code :

```sh
claude plugin marketplace add app-builder-craft/atelier-skills
claude plugin install atelier@atelier-skills
```

Dans Codex :

```sh
codex plugin marketplace add app-builder-craft/atelier-skills
codex plugin add atelier@atelier-skills
```

## S’en servir

Appelle un skill par son nom, `/atelier:briefing` dans Claude Code, ou confie une tâche à un agent en lui donnant ce nom.

| Skill | Ce qu’il fait | Exemple de demande |
|---|---|---|
| `briefing` | Mener le briefing complet jusqu’à ton oui dans BESOIN.md. | Mène le briefing d’une application de suivi des prêts. |
| `plan` | Découper un besoin confirmé en petites tâches vérifiables, dans l’ordre. | Découpe le besoin confirmé pour trois agents. |
| `prototype` | Construire une maquette, ou plusieurs variantes, pour que tu choisisses en essayant. | Fais-moi essayer trois façons de choisir une date. |
| `architect` | Choisir la forme des données, des parties du code et des échanges avec le service. | Où doit vivre le stock, et qui a le droit de le changer ? |
| `challenge` | Comparer plusieurs solutions, puis attaquer celle qu’on préfère, tant qu’on peut encore changer. | Attaque cette décision avant qu’on la construise. |
| `implement` | Réaliser une tâche par petits pas, l’essai d’abord, avec le moins de code possible. | Réalise la tâche 4 du plan. |
| `frontend` | Construire un écran web : attente, refus, erreur, clavier, largeurs. | Construis l’écran de la liste, avec attente, refus et erreur. |
| `refactor` | Améliorer un code qui existe sans changer son résultat, ou remplacer l’ancien sans rien casser. | Remplace l’ancien calcul sans casser les autres écrans. |
| `verify` | Lancer la vraie application, suivre un parcours comme une personne, garder les preuves. | Lance l’application et prouve que l’ajout marche. |
| `review` | Relire un travail fini avec un regard neuf. On choisit le regard selon le risque. | Relis cette branche : défauts et sécurité. |
| `diagnose` | Reproduire une panne ou une lenteur, trouver la vraie cause, prouver la réparation. | La liste saute une ligne quand on descend vite. Trouve pourquoi. |
| `retro` | Transformer les erreurs répétées en contrôles ou en guides. | Qu’est-ce qui nous a fait perdre du temps aujourd’hui ? |
| `pr` | Préparer une PR facile à relire, puis la suivre jusqu’à la décision de Soumaila. | Prépare la PR, puis suis ses contrôles. |
| `ship` | Donner un numéro de version, livrer, surveiller, revenir en arrière. | Prépare la version 1.2 et le retour en arrière. |
| `triage` | Classer les problèmes signalés sur GitHub, repérer les doublons, reproduire les vrais. | Classe les problèmes signalés cette semaine. |
| `orchestrate` | Choisir le bon skill et le bon agent, répartir le travail, signaler les trous. | Répartis ce lot entre plusieurs agents. |
| `handoff` | Écrire une note fiable pour qu’une autre session ou une autre IA continue. | Prépare la reprise pour une autre séance. |
| `automate` | Transformer une tâche répétée en automatisme, avec les moments où tu reprends la main. | Chaque lundi, vérifie les versions. |
| `prompt` | Améliorer une demande ou une consigne pour une IA, et vérifier qu’elle change vraiment quelque chose. | Améliore cette consigne avant que je la donne. |
| `explain` | Réexpliquer un message plus simplement, ou expliquer un code : comment il marche, et pourquoi. | Je n’ai pas compris ton dernier message. |
| `research` | Répondre avec la documentation officielle, chaque phrase reliée à sa source. | Android 17 bloque-t-il le réseau local ? Avec les sources. |
| `recap` | Ce qui a changé, ce qui attend ta décision. En texte ou en vidéo. | Où en est-on, et qu’attends-tu de moi ? |
| `write` | Écrire ou vérifier un guide, une référence, la raison d’un choix. Retirer les phrases creuses. | Écris le guide d’installation. |

## Changer un skill

Lance `./verifier` avant la PR. Il contrôle le format, les liens, la taille et les ordres interdits. Les textes d’origine et leurs licences sont dans [ORIGINES.md](plugins/atelier/ORIGINES.md).
