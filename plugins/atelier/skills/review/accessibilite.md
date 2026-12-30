# L'accessibilité

## Prépare les parcours

Choisis les écrans et les états que le changement touche, y compris erreur, chargement, liste vide, dialogue et retour à l'écran précédent. Lance les contrôles automatiques prévus par le projet sur l'interface qui fonctionne.

Vérifie que chaque outil attendu a produit un rapport valide sur le bon écran. Un rapport absent, invalide ou partiel signifie « audit incomplet ». Examine chaque anomalie sur l'écran concerné, puis distingue les défauts confirmés des vérifications manuelles restantes.

Note l'outil, sa version et la combinaison réellement essayée.

## Joue le parcours sur le web

Prends WCAG 2.2 AA comme repère, avec les exigences du projet. Fais le parcours au clavier seul.

- Avance et recule. Vérifie l'ordre et la visibilité du focus.
- Active les commandes. Essaie les flèches dans les contrôles qui regroupent plusieurs choix.
- Rejoins le contenu principal et vérifie que tu peux quitter chaque zone.

Dans un dialogue modal, le focus entre dans le dialogue, y reste tant qu'il est ouvert et revient à un point logique à la fermeture. Essaie Échap quand le dialogue doit pouvoir se fermer ainsi.

Avec un lecteur d'écran et un navigateur nommés, navigue par titres, régions et liens. Vérifie les noms, rôles et états des commandes, les alternatives d'images, les en-têtes de tableau, le titre et la langue de la page.

Écoute les libellés, champs requis, erreurs associées et annonces de mise à jour dans leur contexte. Vérifie la saisie assistée quand elle s'applique.

Un bouton natif donne déjà un rôle et des actions clavier. Propose de rétablir la sémantique native quand elle suffit, puis d'ajouter ARIA là où elle manque.

Vérifie le zoom à 200 %, le contraste du texte et des contrôles, les couleurs forcées et la réduction des animations. Cherche les informations données uniquement par la couleur et les médias sans commande accessible ou sans alternative utile.

Pour WCAG AA, vérifie ces mesures :

- Au moins 4,5:1 de contraste pour le texte courant.
- Au moins 3:1 pour le grand texte et les éléments visuels de contrôle concernés.
- Des cibles de 24 × 24 pixels CSS selon les règles d'espacement et les exceptions du critère.

Garde la mesure réelle, sans l'arrondir pour atteindre le seuil.

## Joue le parcours sur Android

Sur téléphone ou émulateur, relève la version Android, le modèle ou profil utilisé et la version de TalkBack.

Avec TalkBack, balaie, explore au toucher et active les commandes. Écoute les noms, rôles, états et annonces après une erreur ou une mise à jour.

Dans Compose, inspecte au besoin l'arbre de sémantique pour repérer une action masquée, un libellé répété ou un groupe mal lu. Un geste comme le glisser doit avoir une action accessible qui mène au même résultat.

Vérifie l'ordre et le retour du focus après une boîte de dialogue ou un changement d'écran, avec TalkBack et au clavier externe quand le parcours le prévoit. Mesure la zone réellement activable, avec 48 × 48 dp comme repère Android.

Essaie la police agrandie à 200 %, le contraste et l'espace restant quand le clavier à l'écran est ouvert. Vérifie que les textes et actions restent lisibles et atteignables. Si le projet fournit des contrôles Compose, joue-les sur un parcours important.

## Rapporte l'impact

Décris l'action devenue impossible, difficile ou seulement gênante et indique le réglage qui la révèle. Un résultat automatique vert laisse les essais manuels à faire.

Fais rejouer le même parcours et les contrôles automatiques après la correction. Laisse toute combinaison indisponible « non vérifiée ».
