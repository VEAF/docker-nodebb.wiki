Par Mitch.

Voici une procédure à tester:

```
ssh root@vps1.veaf.org
cd nodebb
make upgrade
```

la version de l'image docker (officielle) utilisée est dans le fichier ~/nodebb/.env:

```
NODEBB_TAG=v1.12.2
```
Dans l'absolu, lancer le make upgrade sans changer le TAG n'aura aucun effet.

On peut changer ce TAG à la main avant d'effectuer le make upgrade (exemple: **v1.12.3**)
On peut également décider de prendre un TAG plus évolutif (**latest-v1.12.x** pour rester dans la même branche, ou **latest-v1.13.x** sur le branche plus récente, ou carrément **latest** si on a pas peur de prendre des risques).

Plus d'informations ici sur les tags disponibles: https://hub.docker.com/r/nodebb/docker/tags

Attention de ne jamais supprimer le répertoire ~/nodebb/data (c'est là où sont persistées toutes les données de NodeBB pour les fichiers et de Redis pour la base de données).

On peut lancer "make" pour afficher l'aide (c'est du fait maison, on peut ajouter d'autres entrées):
```
---------------------------------------------------------------------
-                        Available targets                          -
---------------------------------------------------------------------
help         Display this help text
autoconfig   autoconfig
pull         pull last dependencies
start        start the service
up           up (start alias)
stop         stop the service
upgrade      upgrade
down         remove the service
restart      restart the service
logs         show logs
ps           show status
setup        setup (install)
backup       backup data (compress)
```

Je viens de réaliser un petit backup du jour:

```
make backup
# .....
backup file backups/data-20200116.tgz created
```

Il sera prudent d'effectuer un backup avant chaque upgrade.