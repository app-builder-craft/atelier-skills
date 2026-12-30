# Contrôles automatiques

## 1. Repars d'une copie neuve

Utilise les commandes et versions du projet. Fixe les dépendances à partir du fichier de verrouillage et vérifie qu'une installation neuve le respecte. Vérifie quels scripts de dépendances peuvent tourner et borne les autorisations aux scripts examinés.

Une copie neuve peut manquer de fichiers ignorés par Git. Prépare les réglages, les données de départ et les fichiers d'essai. Pour les essais, utilise des données fabriquées et des accès propres à l'environnement de test.

Sépare les droits et secrets des essais et de la production. Donne à chaque tâche seulement les accès dont elle a besoin.

## 2. Vérifie ce qui peut casser

Fais passer les contrôles rapides avant ceux qui demandent un service ou un parcours complet. Sur les changements concernés, joue les vérifications prévues par le projet.

- Mise en forme et types.
- Construction de l'artefact.
- Essais de comportement.

Adapte les essais au risque.

- Vérifie les droits, les entrées et les dépendances pour les preuves de sécurité.
- Pour une interface, essaie le clavier et le lecteur d'écran. Vérifie aussi le focus et le contraste.
- Mesure les temps de réponse et la taille de l'artefact quand ils changent la décision de livrer.

Conserve les rapports, captures et journaux d'échec utiles, après vérification de leur contenu. Pour corriger un problème, pars du premier échec utile avec sa commande et son environnement.

## 3. Éprouve la mise en service

Vérifie quelles branches ou demandes déclenchent la chaîne, quels résultats bloquent la suite et qui traite un contrôle cassé. Vérifie d'abord que l'essai ne publie rien et ne touche pas la production. Si tu ne peux pas le garantir, reste en lecture seule. Rejoue ensuite une exécution qui doit réussir et une qui doit échouer.

Fais passer l'artefact éprouvé par l'environnement de test, puis en production seulement si on te l'a demandé. Utilise un aperçu seulement s'il sert à essayer le changement et si le projet le permet. Garde les contrôles requis et la validation humaine aux points prévus par le projet.

Pour une fonction activable à part, écris qui en est responsable, quand enlever le réglage et ce qu'il doit faire dans les deux positions. Éprouve les deux positions et le retour à l'état précédent. Évite les réglages imbriqués qui rendent les combinaisons impossibles à vérifier.

Une fois le déploiement stabilisé, prévois le retrait du réglage et du code devenu inutile.

## 4. Garde des résultats fiables

Mesure le temps perdu avant d'optimiser la chaîne. Essaie le cache des dépendances ou le parallélisme des contrôles indépendants. Vérifie que les filtres de chemins couvrent aussi les dépendances partagées et que les contrôles exigés rendent toujours un verdict.

Corrige un essai instable à partir de ses traces. Pour les lectures automatisées, préfère une sortie structurée et distingue un résultat vide d'une commande en échec. Si un outil optionnel manque, vérifie la version et les droits nécessaires ou utilise le moyen de repli du projet.
