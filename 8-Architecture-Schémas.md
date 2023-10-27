# Analyse Frontend
Voici les raisons qui nous ont poussées à utiliser ionic, react et capacitor : 

### 1. Compatibilité multiplateforme :

Ionic avec React et Capacitor.js offre une approche de développement qui permet de créer une application qui fonctionne nativement sur plusieurs plateformes, notamment iOS, Android, et même sur le web. Cela signifie que vous pouvez tirer parti d'un codebase unique pour cibler un large éventail d'appareils, réduisant ainsi la duplication d'efforts et simplifiant la maintenance.

 ### 2. Composants UI riches et prêts à l'emploi :

Ionic propose une bibliothèque complète de composants d'interface utilisateur préconçus qui s'intègrent harmonieusement dans une application. Ces composants sont conçus pour ressembler à des applications natives, offrant ainsi une expérience utilisateur cohérente sur toutes les plateformes.

 ### 3. React pour la productivité du développement :

L'utilisation de React avec Ionic permet de bénéficier des avantages des composants réutilisables. La structure de React simplifie la création d'interfaces utilisateur interactives, tout en favorisant une logique de développement bien organisée. De plus, React possède une forte communauté et donc beaucoup de ressources pour s'inspirer, apprendre, et comprendre.

### 4. Accessibilité à des plugins natifs grâce à Capacitor.js :

Capacitor.js agit comme un pont entre le code web et les fonctionnalités natives des appareils. Il permet d'accéder facilement aux fonctionnalités spécifiques de chaque plateforme, en intégrant des plugins natifs pour des capacités telles que la caméra, la géolocalisation, **les notifications push**, etc.

### 5. Écosystème robuste et support communautaire :

Ionic et React bénéficient tous deux d'une communauté active et d'un support robuste. En choisissant ces technologies, nous avons accès à une abondance de ressources, de documentation et de forums où nous pouvons obtenir de l'aide en cas de problème.

### 6. Rapidité de développement et facilité de test :

Le cycle de développement est accéléré grâce à la possibilité de tester rapidement l'application sur plusieurs plateformes simultanément. Ionic propose de tester directement l'application grâce a nexus, qui permettent de visualiser instantanément les changements apportés à l'application sur des appareils mobile réels.

### 7. Évolutivité et maintenance facilitée :

Grâce à une codebase unique, les mises à jour et les corrections de bugs peuvent être déployées plus facilement sur toutes les plateformes. Cela réduit la complexité de la maintenance et permet de garantir la cohérence de l'expérience utilisateur.

# [Architecture](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/8-Architecture-Schémas#Architecture)
[Schéma représentant l'architecture de l'application Web]

[Explication textuelle du schéma]

[ Toute information technique utile au projet.]

[ Pour rappel :

- Le wiki contient un schéma de l'architecture du projet, représentant les différents éléments qui interagissent. Le schéma est clair et légendé.
- Le schéma d'architecture est accompagné d'un texte explicatif indiquant comment les éléments interagissent.
- Sur base du schéma, le texte explique comment les demandes des clients sont traitées, depuis l'action de l'utilisateur jusqu'à l'effet de cette action sur la page web, en passant par les différents éléments du backend.
]


# [Backend](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/Architecture-et-Backend#Backend)

 ## Technologies choisies
### 1. Justification des choix


###  1.1 MongoDB

Tout d'abord la question s'est posée sur le  type de base de données à choisir: une  relationelles(SQL, PostgreSQL, MariaDB et ...) ou NOSQL. Nous avons opté pour une base de donnée NOSQL et en particulier MongoDB pour les raison suivantes:


* Modélisation flexible : MongoDB se démarque des bases de données relationnelles traditionnelles en offrant une modélisation flexible des données en utilisant des documents JSON (format BSON). Contrairement aux bases de données relationnelles qui nécessitent un schéma strict, MongoDB permet de stocker des données non structurées ou semi-structurées, ce qui est avantageux lorsque les besoins de l'application évoluent avec le temps. 

* Évolutivité horizontale : MongoDB est conçu pour l'évolutivité horizontale. Il permet de distribuer les données sur plusieurs serveurs, facilitant ainsi l'adaptation à des charges de travail élevées. Cette évolutivité horizontale est souvent considérée comme un avantage significatif par rapport aux bases de données relationnelles.

* Indexation efficace : MongoDB offre des options d'indexation puissantes pour optimiser les performances des requêtes. Cela permet d'accélérer les opérations de recherche et d'agrégation, ce qui est essentiel pour les applications nécessitant des performances élevées .

### 1.1.a MongoDB vs MySQL : les différences majeures
Bien que les deux systèmes présentent quelques similitudes, les différences l’emportent clairement. Voici ce qui sépare MongoDB de MySQL dans une comparaison directe :


 Fonctionnement
La différence la plus importante et la plus évidente touche sans aucun doute à leur mode de fonctionnement. MySQL adopte une approche relationnelle. Pour ce faire, toutes les données sont stockées dans des tables contenant des colonnes et des lignes. Elles sont ensuite reliées entre elles par une clé en passant par une requête. En revanche, MongoDB est un système orienté objet ou document. Ce faisant, les données sont stockées au format BSON, qui est similaire à JSON (JavaScript Object Notation). Elles peuvent ensuite être combinées selon les besoins dans ce qui s’appelle des « Collections ». Dans la comparaison MySQL vs MongoDB, les documents ne doivent pas respecter un schéma fixe, alors que les tables sont toujours structurées de manière identique.

Les procédures de requête prennent également des formes différentes pour MySQL et MongoDB. Alors que MySQL mise entièrement sur SQL comme langage de requête et utilise la fonction join pour récupérer des données en interagissant avec d’autres tables, MongoDB adopte une approche différente. MQL (Mongo Query Language) est un langage distinct qui est dédié au traitement des données. Il offre de nombreuses fonctions CRUD (« Create, Read, Update, Delete » pour les création, lecture, mise à jour et suppression). (sources:[lien](https://www.ionos.fr/digitalguide/hebergement/aspects-techniques/mysql-vs-mongodb/#:~:text=Avantages%20et%20inconv%C3%A9nients%20de%20MongoDB,-Avantages%20%3A&text=Souplesse%20%3A%20MongoDB%20est%20tr%C3%A8s%20flexible,de%20vue%20de%20la%20s%C3%A9curit%C3%A9))


### 1.2 Node.js


Il y avait d'autres alternatives à Node.js notamment: Angular, ASP.NET, Perl, Ruby mais notre choix porte sur la technologie Node js pour les raisons suivantes:


* Haute performance : Node.js est basé sur le moteur V8 de Google, ce qui lui confère des performances élevées. Il est capable de gérer de nombreuses connexions simultanées de manière asynchrone, ce qui le rend idéal pour les applications en temps réel.

* Évolutivité : Node.js utilise une architecture basée sur des événements et des E/S non bloquantes, ce qui le rend particulièrement adapté pour créer des applications évolutives capable de gérer un grand nombre de demandes concurrentes.

* Une bonne stack technique
En utilisant du JavaScript côté serveur en backend et côté interface frontend avec les différents frameworks frontend tels que le React.js, le Next.js, Vue.Js ou Angular.js, votre application web utilise du JavaScript partout.

* Réduire le temps de développement
Le temps de développement peut être considérablement réduit avec le Node.js. Le code JavaScript peut être partagé sur le frontend et le backend par un seul développeur grâce au Node.js.

(sources : [lien](https://webvision360.com/blog/technologies-web-developpement/agence-node-js))

Notre application ayant pour but de fournir l'état de l'eau d'un ou des aquarium à différents moment de la journée dont plusieurs requêtes possibles elle colle le mieux à notre application.


### 1.3 Express
Le choix d'express s'imposait du fait d'avoir choisi NodeJS et voici les raisons qui la sous-tendent.

Rapidité de développement : Express.js est reconnu pour sa simplicité et sa rapidité de développement. Il fournit une structure de base pour le développement web, ce qui permet aux développeurs de se concentrer sur la logique métier plutôt que sur les détails techniques.

Modularité : Express.js est modulaire et offre une grande flexibilité pour ajouter des fonctionnalités personnalisées. Cela permet aux développeurs de construire des applications web adaptées à leurs besoins spécifiques.

Grande adoption : Express.js est l'un des frameworks web les plus populaires pour Node.js. Sa large adoption signifie qu'il dispose d'une grande communauté de développeurs, de nombreuses bibliothèques tierces et de ressources pour l'apprentissage (source :[site officiel Express.js](https://expressjs.com/)).


En résumé, MongoDB se démarque par sa modélisation flexible et son évolutivité horizontale vu que notre application est appélée à évoluer, Node.js par ses performances élevées et son évolutivité, et Express.js par sa rapidité de développement et sa modularité. Ces technologies ont été choisies pour leur pertinence dans la création d'applications modernes et évolutives, et elles ont une adoption significative dans l'industrie du développement web.

2. Organisation du code


3. Diagrammes
![image](https://github.com/Martin-Hayot/Projet-Integration-2023/assets/93136077/649a2b61-ae79-41f0-aa6a-49b993434240)

3.1 Explication de la DB


3.2 Explication du schéma


Selon le schéma nous avons 4 classes à savoir:


User: Enregistre les données sur les utilisateurs de l'aquarium
Aquarium: Renseigne sur le code, nom, la date d'achat et l'utilisateur à qui il appartien
Composant chimique: Renseigne sur le nom du composant chimique et l'unité de mesure.
Mesure: Il est née de la classe aquarium et composant chimique et nous permet de prendre les mésure de chaque composant journalièrement et aussi en fonction des heures

Relations :

Un utilisateur (User) peut posséder plusieurs aquariums (Aquarium); User (1) <-> Aquarium (*).

Un aquarium (Aquarium) appartient à un utilisateur; (User) Aquarium (1) <-> User (1).

Un composant chimique (ChemicalComponent) peut être utilisé dans plusieurs mesures (Mesure); ChemicalComponent (1) <-> Mesure (*).

Une mesure (Mesure) est associée à un aquarium (Aquarium) et à un composant chimique (ChemicalComponent).
Mesure (1) <-> Aquarium (1)
Mesure (1) <-> ChemicalComponent (1)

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