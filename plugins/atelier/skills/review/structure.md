# La structure

Commence par les conventions écrites et les frontières du projet. Cite la règle et sa ligne quand un changement l'enfreint.

Les signes ci-dessous invitent à vérifier un cas précis. Laisse aux outils les règles qu'ils appliquent déjà.

## Repère ce qui devient difficile à changer

- Un nom vague peut cacher plusieurs responsabilités. Si un nom juste ne vient pas, cherche ce que l'unité devrait faire.
- Une logique dupliquée peut diverger. Cherche d'abord la fonction de référence que les deux chemins pourraient appeler.
- Une méthode qui passe surtout par les données d'un autre objet appartient peut-être à cet objet.
- Des champs qui voyagent ensemble peuvent devenir un seul type. Une chaîne ou un nombre qui cache une notion importante peut aussi mériter un type dédié.
- Des branches répétées sur le même cas peuvent disparaître avec un modèle explicite ou une répartition commune.
- Des retouches éparpillées pour une seule décision suggèrent de réunir ce qui change ensemble. Un fichier modifié pour des raisons sans rapport suggère de séparer ses responsabilités.
- Une abstraction prévue pour un usage hypothétique ou un relais qui transmet tout mérite d'être remis en question.
- Une longue chaîne d'appels peut exposer une organisation interne dont l'appelant ne devrait pas dépendre.
- Une sous-classe qui ignore l'essentiel de ce qu'elle hérite révèle parfois qu'une composition serait plus directe.

## Propose un geste qui simplifie

Compte les états, règles et intermédiaires que le lecteur doit suivre avant et après. Un déplacement de code peut laisser toute la complexité en place.

Cherche une façon de supprimer une branche, une couche ou un mode en conservant le comportement. Par exemple, un type qui distingue deux états valides peut ôter les conversions forcées et les valeurs de secours qui masquent un état incohérent.

Vérifie qu'une règle reste dans le module qui possède la décision, que les dépendances vont dans le bon sens et qu'un cas particulier ne se répand pas dans les chemins partagés.

Repère aussi les mises à jour liées qui peuvent rester à moitié faites et les étapes rendues séquentielles sans dépendance réelle. Propose une opération atomique ou des étapes indépendantes si cela rend le déroulement plus sûr ou plus clair.

Regarde la taille du code résultant et celle du diff. Un fichier qui franchit environ mille lignes appelle une lecture attentive de ses responsabilités. Juge l'effet observé avant de demander un découpage.

Si le diff mélange plusieurs décisions, propose des changements autonomes et vérifiables, par parcours, module ou ordre de dépendance. Sépare une réorganisation importante du nouveau comportement. Une suppression entière ou une transformation mécanique peut se lire d'un bloc si sa preuve est simple.

Signale aussi les morceaux devenus orphelins pour que l'auteur vérifie leur usage.

Dans ce regard, fais remonter d'abord les régressions de structure qui compliquent les prochaines modifications. Décris ensuite les simplifications qui retirent vraiment de la complexité. Laisse les préférences de présentation au rang de suggestions.

Pour chaque correction structurelle, nomme le déplacement ou la suppression qui rendrait le code plus simple et ce qui prouverait que le comportement tient toujours.
