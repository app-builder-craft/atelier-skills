# La sécurité

## Suis la provenance des données

Nomme ce qu'il faut protéger et suis chaque entrée jusqu'à son effet. Demande qui a écrit la valeur. Un autre processus peut avoir écrit la valeur dans un fichier que le système te donne à lire.

À chaque endroit où ces données entrent dans le code ou déclenchent une action, cherche ce qui permettrait :

- d'usurper une identité ou de gagner des droits ;
- de modifier des données ou d'agir sans laisser de trace ;
- de faire fuiter des données ou de saturer le service.

Appuie les constats sur le code, la configuration et les essais défensifs du projet.

## Vérifie les contrôles qui s'appliquent

### Les accès

Vérifie au serveur l'identité, puis le droit sur la ressource et l'action pour chaque requête. Suis le contrat pour les refus, leur ordre et les effets interdits. Un champ caché n'est pas protégé : sans le droit, la réponse du serveur ne contient ni le champ ni sa valeur ([qui décide](../architect/service-et-ecrans.md)). Cherche une preuve dans le stockage quand un refus doit empêcher toute écriture.

Vérifie la portée des jetons et, selon le mécanisme, signature, émetteur et expiration. Contrôle le hachage des mots de passe par une bibliothèque éprouvée, l'expiration des sessions, les réinitialisations à usage unique et le stockage protégé des jetons.

Avec des cookies de session web, vérifie `HttpOnly`, `Secure`, `SameSite` et la protection contre les requêtes intersites. Pour la limitation de débit, identifie le client par des intermédiaires de confiance et vérifie des compteurs partagés si plusieurs instances répondent.

### Les entrées et sorties

Vérifie au point d'entrée types, bornes, formats et champs permis, puis le traitement des champs inconnus selon le contrat. Pour un fichier, vérifie taille et type par le contenu. Cherche des requêtes paramétrées et un encodage adapté à la sortie HTML.

Vérifie les origines web autorisées, les en-têtes de protection et le transport chiffré. Les erreurs publiques restent sobres. Les journaux et alertes permettent de suivre un refus sans livrer de détails sensibles.

### Les adresses et chemins

Si le serveur contacte une destination issue d'une entrée, vérifie l'autorisation du protocole, de l'hôte et des adresses effectivement contactées, y compris lors des redirections ou reprises.

Pour supprimer, déplacer ou écraser, vérifie que la cible résolue est sous une racine permise, distincte de celle-ci, et que son appartenance est prouvée par une source fiable avant l'action. Vérifie que la cible reste protégée entre la décision et l'action et qu'un refus arrête l'opération.

### Les usages de l'IA

Vérifie que les textes externes et les sorties du modèle sont traités comme des données non fiables. Cherche dans le code :

- la validation du format des réponses et des arguments d'outils ;
- les limites d'action et de coût ;
- le contrôle des droits.

Écarte les secrets et isole les données de chaque espace, y compris dans l'index de recherche.

### Les secrets et données personnelles

Relève l'emplacement d'un secret exposé sans recopier sa valeur. Demande sa révocation et son remplacement avant de traiter l'historique.

Vérifie quelles données sont collectées, dans quel but, avec quels droits et pour combien de temps. Distingue les données sensibles et cherche où la collecte pourrait être réduite.

Suis les copies dans les sauvegardes, caches, index, journaux et services tiers. Vérifie la décision qui autorise chaque partage, ainsi que la suppression, l'export, la correction et la protection des copies.

## Relis les dépendances

Repère le dossier qui possède le verrouillage, puis compare le manifeste, le verrouillage et la configuration d'intégration continue. Si les indices se contredisent, note que la preuve d'installation manque.

Vérifie que les scripts de dépendances sont bloqués avant leur première exécution, que leur source et leur version exactes sont examinées et que seules les exceptions nécessaires sont permises. Cherche une preuve de réinstallation à verrouillage inchangé.

Vérifie que le natif ou l'outil officiel ne suffisait pas ([choisir un outil](../architect/outil.md)), puis la provenance, le nom, la maintenance, la licence et les signatures disponibles. Un audit des avis connus complète cette lecture.

Pour un avis grave, vérifie si le code est atteint à l'exécution, à la construction, pendant les essais ou au déploiement. Propose une correction ciblée et vérifiable. Un report demande une raison et une date de réexamen.
