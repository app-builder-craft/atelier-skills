# Des types qui empêchent l'erreur

## Valide à l'entrée

Traite les données qui arrivent d'une requête, du disque, de la base, des arguments ou de la configuration comme des valeurs à vérifier.

Parse-les une fois à la frontière avec le schéma en vigueur et retourne un type du projet ou un refus explicite. Laisse le contrat décider du sort des champs inconnus et des formats stockés par les anciennes versions.

Dans le reste du code, utilise le type obtenu. Si un contrat, un schéma ou un type généré fait foi, dérive la forme dont tu as besoin depuis cette source.

## Fais décrire la règle par le type

- **Deux valeurs de même forme.** Donne des types distincts aux identifiants de notions différentes si on risque de les inverser. Valide leur forme à la création.
- **Plusieurs états.** Donne un nom à chaque variante et garde seulement ses champs. Un résultat peut être en attente, prêt avec sa valeur, ou en erreur avec sa cause. Fais vérifier le traitement de toutes les variantes par le compilateur.
- **Une forme qui préserve une règle.** Une liste peut rester quelconque si le code sait traiter le vide. Pour lire forcément un premier élément, représente la liste avec une tête et le reste, ou retourne une absence possible. Représente un intervalle par un début et une durée validée, finie et positive ou nulle selon le contrat, puis calcule la fin.

## En TypeScript

- Reçois les données externes en `unknown`. Utilise le schéma de validation déjà présent et infère son type. Pour un type déjà fixé, fais vérifier que le schéma le produit.
- Pour un identifiant distingué par une marque de type, utilise la convention du projet et une fonction de validation qui prouve sa forme. Pour une liste non vide, `[T, ...T[]]` porte la règle. Une série de paires peut se représenter par `[T, T][]`.
- Pour préciser le type, essaie d'abord le champ qui nomme la variante, puis `in`, `typeof` ou `instanceof`, puis une fonction `isX` qui vérifie toute sa promesse. Une conversion forcée ne convient qu'après validation. Si le code réclame un `!`, cherche quelle possibilité il faut traiter ou quelle garantie manque dans la signature.
- Dans le cas par défaut du `switch`, fais vérifier que la variante restante est de type `never`. Utilise `satisfies` pour vérifier la forme d'un objet tout en gardant ses types littéraux. Dérive aussi les formes partielles ou les signatures avec `Pick`, `Omit` ou `ReturnType` selon le besoin.
- Si plusieurs arguments prêtent à confusion, donne-leur des noms dans un objet. Dans un chemin où les allocations comptent, mesure le coût. Pour diagnostiquer un comportement, utilise les journaux structurés du projet avec le contexte utile et retire les traces de débogage.
