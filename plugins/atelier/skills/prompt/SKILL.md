---
name: prompt
description: Écrire une consigne que l'IA peut suivre et vérifier. À employer pour reformuler une demande, préparer des instructions durables ou mesurer l'effet de leur texte.
---

# Prompt

Lis d'abord les [règles communes](../../REGLES.md) : elles l'emportent.

Transforme la demande en consigne pour une IA.
À la fin, l'agent doit savoir quoi faire et quelle preuve rapporter.

| Situation | Quoi faire |
|---|---|
| La demande doit devenir une consigne prête à copier | Suis cette page. |
| Un mot peut faire construire deux choses différentes | Lis [vocabulaire.md](vocabulaire.md). |
| La consigne sera relue dans plusieurs sessions | Lis aussi [consigne-durable.md](consigne-durable.md). |
| Il faut savoir si du texte change le travail | Lis [audit.md](audit.md). |

## 1. Fixe le résultat demandé

Pars des mots du propriétaire et regarde les fichiers ou le code dont il parle. Dis en une phrase ce que l'agent devra livrer.

Fais apparaître les contraintes oubliées qui changent le travail. Si plusieurs problèmes se ressemblent, nomme-les et donne le signe qui permet de les distinguer. Garde le périmètre demandé.

## 2. Trouve la matière et la preuve

Dans ce périmètre, cherche ce qu'un spécialiste ferait pour tirer une conclusion plus solide. Par exemple, il relirait la sortie brute d'un essai avant de reprendre le résumé qu'un agent en a fait.

Précise les éléments qui vont changer l'action.

- Donne la source de départ. Choisis la donnée d'origine quand elle est disponible.
- Indique la méthode. Nomme un outil du projet quand son choix compte.
- Donne un résultat observable à chaque étape. Indique comment un essai ou une autre source peut le confirmer.

Si un essai peut départager des options, demande un petit prototype et une recommandation appuyée sur ce qu'il montre. Laisse au propriétaire les décisions d'usage ou de préférence, même quand l'essai les éclaire.

## 3. Écris la consigne prête à copier

Commence par le but et le livrable. Donne ensuite les limites, les sources à ouvrir et les actions dans l'ordre.

Écris chaque étape avec le verbe qui dit ce que l'agent fait. Préfère « compare les deux sorties » à « analyse en profondeur ». Garde le même nom quand tu parles de la même chose.

Par exemple, pour « trouve pourquoi l'import échoue », écris ceci.

> Pars de la trace brute du dernier import. Relève la première ligne qui échoue et rejoue l'import avec une entrée fictive du même format. Rends la première erreur reproduite avec la commande et son résultat.

## 4. Relis du point de vue de l'agent

Vérifie qu'il peut commencer avec les sources nommées et reconnaître un résultat qui répond à la demande. Si une action n'a pas de fin visible, précise ce qu'elle doit produire avant de lui donner l'étape suivante.

Pour une reformulation seule, livre la consigne sans la lancer.

## C'est fini quand

- La consigne prête à copier nomme le résultat et les limites.
- Chaque étape indique quoi ouvrir ou faire et comment constater qu'elle est terminée.
- Les choix qui demandent une décision du propriétaire sont visibles.
