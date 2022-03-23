Le "MERN stack" est l'une des nombreuses variantes du "MEAN stack" (MongoDB Express Angular Node), où le framework frontal Angular.js est ici remplacé par la bibliothèque Javascript libre React.js.
MERN signifie donc MongoDB, Express, React, Node.
Le MERN stack est une solution complète qui premet de créer un projet en suivant une architecture sur les 3 niveaux.

* Frontend avec React: React est utilsé pour créer des applications dynamiques côté client en HTML et permet de créer des interfaces complexes via des composants simples et avec un minimum de code.
De plus ReactJs crée son propre DOM virtuel où sont rattachés les composants. Cette approche donne beaucoup de flexibilité et de bonnes performences car React calcule quel changement dans le DOM a besoin d’être fait, et change juste la partie qui a besoin d’être mise à jour. De cette manière, cela évite les opérations inutiles dans le DOM et donc plus de rapidité.

* Backend avec Node et Express: J'ai décidé d'utiliser NodeJs car premièrement il me permet de rester dans un environnement(frontend et backend) essentiellement en javascript. De plus, Node à l'avantage de pouvoir accèder au gestionnaire de paquets "npm" et donc permet d'installer et de gérer des modules externes dans le projet NodeJs. Concernant maintenant Express, j'ai pris la décision de travailler avec ce framework car il permet de faciliter la création d'applications qui acceptent en entrée des requêtes HTTP et qui retourne des requêtes HTTP pour le navigateur.

* Base de données MongoDB: MongoDB est une base de données NoSQL orienté documents fonctionnant très bien avec Node et permet de manière simple le stockage, la manipulation et la représentation des données JSON à chaque niveau de l'application. (documents JSON créés dans le frontend et envoyés au serveur Express où ils peuvent être traité et stockés directement dans MongoDB pour une récupération ultérieure).

La solution MERN permet donc de créer une application web complète en Javascript/JSON.