# Découper un changement ou ranger des commits

Si plusieurs changements gagneraient à être relus séparément, propose leur ordre et leurs dépendances. Montre où se trouve le changement de comportement si les retouches de forme le rendent difficile à repérer.

Après un rangement local des commits demandé par le propriétaire, compare l'arbre obtenu à l'arbre d'origine avant tout envoi autorisé. Si le contenu a changé par erreur, montre l'écart et n'envoie rien avant d'avoir retrouvé le contenu prévu.

Pour une pile, garde les bases et les commits de chaque PR dans l'ordre et relève le premier blocage. Un changement de base qui affecte le résultat exige de nouvelles preuves.
