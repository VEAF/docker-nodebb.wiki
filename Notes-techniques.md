**28/11/2020**

Notes techniques de ce jour, par Mitch:

en inspectant le Dockerfile de l'image NodeBB officielle, on s'aperçoit que la construction de l'image passe par un "npm install":

```
FROM node:lts

RUN mkdir -p /usr/src/app
WORKDIR /usr/src/app

ARG NODE_ENV
ENV NODE_ENV $NODE_ENV

COPY install/package.json /usr/src/app/package.json

RUN npm install --only=prod && \
    npm cache clean --force
    
COPY . /usr/src/app

ENV NODE_ENV=production \
    daemon=false \
    silent=false

EXPOSE 4567

CMD node ./nodebb build ;  node ./nodebb start
```

Nous pouvons alors envisager 2 approches:
- 1 - monter le fichier package.json depuis le système hôte (qui contiendra toutes les dépendances qu'on souhaite ajouter, comme les plugins)
- 2 - construire notre image docker nodebb avec le fichier package.json

Dans les 2 approches, l'utilisation de l'interface d'administration pour l'ajout de plugins semble inutile / impossible.

J'envisage plus facilement l'approche n°2 car on pourrait alors éviter de maintenir le fichier package.json (ce qui est pas toujours facile).

=> Je démarre dès maintenant la mise en place de la solution n°2 (sur l'environnement de test https://test.community.veaf.org/)