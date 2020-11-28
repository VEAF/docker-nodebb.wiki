NodeBB est une solution logicielle opensource (https://github.com/NodeBB/NodeBB).
Nous utilisons l'image docker officielle pour faire tourner ce serveur (Node + NodeBB) derrière un reverse-proxy (lui aussi sous docker).

Pour faciliter l'administration de l'outil, un ensemble de scripts (https://github.com/VEAF/docker-nodebb) permet son administration avec quelques lignes de commandes élémentaires.

La stack (administrée via docker-compose) regroupe:
- le service nodebb
- le service redis (qui est configuré pour persister les données du forum sur le disque dur)

Les fichiers (images / documents) sont eux persistés directement sur le système de fichier de l'hôte.