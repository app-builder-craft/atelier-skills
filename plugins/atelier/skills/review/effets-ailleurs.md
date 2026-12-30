# Ce que cela casse ailleurs

## Suis les effets au-delà des fichiers modifiés

Décris le comportement qui change, même quand le diff paraît petit. Suis les producteurs et les consommateurs du contrat à travers les modules et les langages.

Cherche les effets qu'une recherche du nom de la fonction laisserait passer :

- une réponse JSON, une colonne ou un format binaire modifié ;
- une valeur par défaut qui change ;
- un réglage qui active une fonction.

Vérifie les anciennes données et versions clientes, les consommateurs indirects et l'ordre des opérations au démarrage, pendant une reprise ou à la fermeture. Pour une bibliothèque, lis le code de la version verrouillée et ses éventuelles adaptations locales.

Vérifie aussi la capacité de construire et de lancer le projet comme avant. Regarde :

- les noms des variables, la provenance des secrets et les ports ;
- les scripts devenus obligatoires ;
- les migrations et le retour à la version précédente.

Vérifie qu'une fonction réservée reste fermée quand le réglage est désactivé ou absent.

Un changement de dépendance se relit avec son historique de versions, ses notes de migration et le diff du verrouillage, y compris les dépendances indirectes. Pour isoler une panne, préfère une mise à jour à la fois ou un petit groupe indissociable, avec les mêmes essais avant et après. Vérifie aussi les risques de provenance et d'installation avec le regard sécurité.

Sur un trajet coûteux, suis le volume réel. Cherche une requête par ligne, une lecture sans limite, du calcul bloquant, des rendus répétés ou des objets volumineux créés à chaque appel. Indique la mesure qui permettrait de décider si le signal mérite une correction.

Si une lenteur doit être confirmée, poursuis avec `diagnose`.

## Prouve ce dont dépend la sécurité du changement

Choisis le ou les deux faits qui feraient tomber les principaux risques. Par exemple, « l'ancien client sait encore lire la réponse quand le champ est absent ».

Cite d'abord le code, déroule le scénario d'échec, puis cherche un essai existant qui appelle le vrai code avec les versions concernées. Joue le parcours dans l'application si c'est le moyen de vérifier l'effet. S'il faut écrire une sonde, demande son exécution dans la copie de travail distincte prévue par la revue.

Pour chaque risque, décris la chaîne, la vraisemblance et le coût. Indique ce qui est démontré, ce que tu as écarté avec preuve et ce qui reste ouvert.

Donne le contrôle le moins coûteux qui ferait changer le bilan. Précise jusqu'où va la preuve, de la ligne lue au scénario exécuté.
