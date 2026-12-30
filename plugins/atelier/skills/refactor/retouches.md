# Préparer une retouche particulière

## Nettoyer une modification en cours

Compare-la à la base de la demande ou, à défaut, à la branche d'origine, en incluant les changements locaux. Cherche dans ce diff :

- les conversions forcées qui masquent un type.
- les blocs de gestion d'erreurs sans raison.
- les conditions trop imbriquées.

Si une autre personne relit, fais-lui signaler les symboles précis en lecture seule.

## Traiter un commentaire qui impose une règle

Vérifie une contrainte externe dans sa source. Garde sa note avec une question ouverte si elle reste invérifiable.

Pour une règle interne cachée dans un avertissement, propose une vérification par le type, le code, un essai ou un contrôle du projet. Si un commentaire désactive un contrôle de sûreté ou de typage, lis la règle. Répare la cause dans le périmètre avant de réactiver le contrôle.

## Répéter une édition

Pour une série d'éditions mécaniques, éprouve la transformation sur un cas témoin. Rejoue les contrôles qui montrent que le résultat est resté le même.
