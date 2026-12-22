# API de gestion d’un club

Ce prototype de cours organise les routes Express d’un club autour des adhérents, des matchs et des actualités.

## Ce que j’ai appris

J’ai appris à organiser le parcours d’une requête en trois étapes. La route désigne le contrôleur, qui doit lire la requête puis déléguer le traitement à un service.

## État du prototype

[app.js](app.js) ouvre une base SQLite locale et enregistre les groupes de routes. Le parcours des adhérents commence dans [adherentRoutes](routes/adherentRoutes.js) et continue dans [adherentController](controllers/adherentController.js).

Plusieurs traitements restent à écrire, notamment [l’inscription et la connexion](services/authService.js). Ce dépôt illustre la structure de l’API. Pour l’explorer, utiliser uniquement des données fictives et une base SQLite locale.

Avec Node.js 24, lancer `npm ci` puis `node config/db.js` et `node app.js` depuis la racine. Le module intégré `node:sqlite` crée les tables dans le fichier local indiqué par `config.js`.
