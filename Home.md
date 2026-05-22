## Préambule

L'architecture d'Open-Task est conçue pour être modulaire et évolutive. Le backend est organisé autour de modules NestJS, chacun responsable d'une fonctionnalité spécifique (authentification, gestion des listes, gestion des tâches). Le frontend utilise Nuxt pour gérer le routage et l'état de l'application, tout en intégrant des composants réutilisables pour une meilleure maintenabilité.

### [Couverture Backend](https://github.com/esteban-m/open-task/wiki/Couverture-Backend)

Développé avec NestJS, un framework Node.js pour construire des applications serveur efficaces et évolutives. Prisma est utilisé comme ORM pour la gestion de la base de données PostgreSQL, et Socket.io pour la communication en temps réel.

### [Couverture Frontend](https://github.com/esteban-m/open-task/wiki/Couverture-Frontend)

Construit avec Nuxt, un framework basé sur Vue.js, qui facilite le développement d'applications universelles. Pinia est utilisé pour la gestion de l'état, tandis que Tailwind CSS permet de créer des interfaces utilisateur réactives et esthétiques.

### [Couverture des tests](https://github.com/esteban-m/open-task/wiki/Couverture-des-tests) - [Couverture Scripts](https://github.com/esteban-m/open-task/wiki/Couverture-Scripts)

Le dépôt inclut des tests unitaires et des tests end-to-end (e2e) pour assurer la qualité du code. Les tests sont intégrés dans le processus CI, avec une couverture de code mesurée par Codecov.