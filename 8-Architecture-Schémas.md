# Architecture du projet
![Architecture](https://github.com/Martin-Hayot/Projet-Integration-2023/assets/92374656/0a3c79a1-d354-457b-b604-59f2ae0f0adf)

## Explication du schéma
* Dans la partie `client` il y a deux entités, l'utilisateur (qu'il soit enregistrer ou pas, admin ou pas) et la sonde, la différence entre ces deux entités est que, l'utilisateur va passer par une interface utilisateur, le `frontend` pour interagir avec l'ensemble du projet alors que la sonde va directement communiquer avec le `backend`.

* Dans la partie `serveurs` sont représentés comment les services du projet. Le `frontend` permet au client d'interagir avec le `backend` qui permet lui-même d'interagir avec la `base de données`. Le `frontend` et `backend` se trouve physiquement sur la même machine, c'est pourquoi ils sont regroupés dans une partie `VPS OVH`.

* Quand un client veut interagir avec notre projet, il se connecte d'abord avec le `frontend` qui va lui permettre d'envoyer des requêtes au `backend` pour interagir avec la `base de données`.

* Quand une sonde veut interagir avec le projet pour lire ou écrire dans la `base de données`, elle va directement passé par le `backend` pour gérer ces requêtes.
# Diagrammes DB
![image](https://github.com/Martin-Hayot/Projet-Integration-2023/assets/93136077/3b2b86ea-7c19-4cae-8827-f744b9f5600e)


## Explication de la DB


### Explication du schéma


Selon le schéma nous avons 8 tables  à savoir:


User: Enregistre les données sur l'utilisateurs d'un aquarium tels que le code,  nom, prénom le mail et le mot de passe
Aquarium: Renseigne sur le code, nom et l'utilisateur à qui il appartien (clé étrangère )
Composant chimique: Renseigne sur le code, le nom du composant chimique la valeur minimum et maximale de ce composant.
diagnostique: ayant le code, la date du diagnostique, le code de l'aquarium associé (clé étrangère)

data: Il a le code de la date, la mesure et la fréquence mesure et le code diagnostique (clé étrangère)

report: Il est née de l'association des tables composant chimique et diagnostique. Ces 2 codes constituent le clé primaire et nous permettent de mesurer la teneur en composant chimique et les fréquences réelles.

ticket: Muni d'un identifiant, d'un message et d'un champ archié il a comme clé étrangère l'identifiant de la catégorie.

Category: Il possède un identifiant et le libellé de la catégorie

Relations :

Un utilisateur (User) peut posséder un ou plusieurs aquariums (Aquarium); User (1,n) 

Un aquarium (Aquarium) appartient à un et un seul utilisateur; (User) Aquarium (1,1)

Un composant chimique (ChemicalComponent) peut être rapporté à plusieurs diagnostiques (diagnostic) (1,n).

Un diagnostique (diagnostic) peut être rapporté à plusieurs composants chimiques (1,n) et permet d'avoir les mesure et fréquences réelle mesurées

Une categorie peut posséder plusieurs catégories (1,n) et il est lié à un seul Ticket (1,1)

Une data est associée à un diagnostic (1,1) et un diagnostic peut avoir plusieurs data(1,n)


# Archi Sonde
![image](https://github.com/Martin-Hayot/Projet-Integration-2023/assets/92597536/ab20cd24-116f-42d5-9d3c-6dc85551f7e8)

# [API](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/API#Api)
[Explication des choix de conception de l'API : Principes de nommage, technologie utilisée, outils,...]

[Lien vers la liste des endpoints documentés](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/Documentation-de-l'API)

[ Pour rappel :

- Les choix de conception de l'API sont expliqués sur le Wiki : Ressources exposées, choix de nommage, technologie utilisée… Les noms et conventions utilisés sont cohérents.
- La documentation de l'API est accessible depuis le Wiki. Elle est claire et bien organisée.
- "Pour chaque ressource, une section détaille :
    - la description de la ressource
    - les endpoints associés et les méthodes pour y accéder
    - les éventuels paramètres disponibles
    - un exemple de requête
    - un exemple de réponse"
- L'API respecte globalement les principes REST
- Le groupe peut présenter un exemple fonctionnel de endpoint de l'API (par ex. avec curl). Tous les étudiants peuvent en expliquer le fonctionnement.
- Le groupe utilise un outil adéquat dédié pour tester son API lors du développement]

# Structure de fichiers
```
Projet-Integration-2023 
├─ README.md
│
├─ .github/workflows
│  └─ config.yml
│
├─ backend
│  ├─ .env
│  │   
│  ├─ middleware
│  │   └─ ...
│  ├─ models
│  │   └─ ...
│  ├─ routes
│  │   └─ ...
│  ├─ tests
│  │   └─ ...
│  ├─ server.js
│  └─ package.json
│
└─ g-sonde (frontend)
   ├─ dist
   │   └─ index.html
   │   
   ├─ .env
   │   
   ├─ src
   │   ├─ Assets
   │   │   └─ ...
   │   ├─ Components
   │   │   └─ ...
   │   ├─ Pages
   │   │   └─ ...
   │   ├─ tests
   │   │   └─ ...
   │   └─ main.tsx
   │
   └─ package.json
```

## Explication de la structure du projet

.github/workflows est le fichier qui contient tout les fichiers propre a Github actions (tests automatiques et du déploiement continu.

g-sonde est la partie frontend du projet, voici comment elle est structurée :

* Assets, contenant toutes les images que nous utilisons pour l'application
* Components, pour tous les composants que nous réutilisons dans les pages
* main.tsx, le fichier principal du frontend
* .env, contient l'adresse du backend
* tests, contient les tests

La structure du backend :

* config, contenant la configuration pour les connexions
* middleware permettant de rajouter de la sécurité dans le système de connexion
* models, contenant tous les modèles des données qu'on va récupérer et envoyer
* routes, contenant toutes les routes pour accéder au backend.
* index.js permettant de lancer le backend
* package.json contenant toutes les librairies externes qu'on utilise.
* .env, contient tous les credentials et l'adresse du frontend pour la cors(Cross-origin resource sharing)
* tests, contient les tests

# Configuration et hébergement

Voir partie [11 Hébergement](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/11-H%C3%A9bergement) et partie [12 Déploiement et DevOps](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/12-D%C3%A9ploiement-et-DevOps).
