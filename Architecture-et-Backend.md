# Analyse Frontend
Voici les raisons qui nous ont poussé à utiliser ionic, react et capacitor : 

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

# [Architecture](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/Architecture-et-Backend#Architecture)
[Schéma représentant l'architecture de l'application Web]

[Explication textuelle du schéma]

[ Toute information technique utile au projet.]

[ Pour rappel :

- Le wiki contient un schéma de l'architecture du projet, représentant les différents éléments qui interagissent. Le schéma est clair et légendé.
- Le schéma d'architecture est accompagné d'un texte explicatif indiquant comment les éléments interagissent.
- Sur base du schéma, le texte explique comment les demandes des clients sont traitées, depuis l'action de l'utilisateur jusqu'à l'effet de cette action sur la page web, en passant par les différents éléments du backend.
]
# [Backend](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/Architecture-et-Backend#Backend)
[Technologie choisie]

1. Justification du choix

[Cette justification (et toutes celles qui suivent) doit être argumentée avec indication des sources utilisées (par ex. lien vers la biblio spécifiant le n° de la ressource). Elle doit mentionner les technologies concurrentes et indiquer en quoi celle choisie se démarque des autres. Le choix effectué ne doit pas être trivial.

Exemples de ce qu'il ne faut pas faire : "Nous avons choisi Django"

- "parce que nous avons fait du Python en Q1 "
- "parce que nous avions envie d'apprendre cette technologique "
- "parce que c'est une technologie très utilisée sur Internet ]
2. Organisation du code

[Présentation La structure/hiérarchie des fichiers et dossiers du code source du backend]

3. Diagramme de classes UML
[Diagramme de classes] [Explication textuelle du diagramme de classes]

4. Fonctionnement
[Explication du fonctionnement du backend. Par exemple : Explication du "voyage" d'une requête entre la réception de la requête sur une route donnée et l'envoi d'une réponse]

# [Base de données](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/Architecture-et-Backend#Base-de-donnees)
 ### Technologie choisie

*  MongoDB


Nous avons choisi MongoDB pour les raison suivante:
Modélisation flexible : MongoDB se démarque des bases de données relationnelles traditionnelles en offrant une modélisation flexible des données en utilisant des documents JSON (format BSON). Contrairement aux bases de données relationnelles qui nécessitent un schéma strict, MongoDB permet de stocker des données non structurées ou semi-structurées, ce qui est avantageux lorsque les besoins de l'application évoluent avec le temps (source : [site officiel MongoDB](https://www.mongodb.com/)).

* Évolutivité horizontale : MongoDB est conçu pour l'évolutivité horizontale. Il permet de distribuer les données sur plusieurs serveurs, facilitant ainsi l'adaptation à des charges de travail élevées. Cette évolutivité horizontale est souvent considérée comme un avantage significatif par rapport aux bases de données relationnelles (source : [site officiel MongoDB](https://www.mongodb.com/)).

* Indexation efficace : MongoDB offre des options d'indexation puissantes pour optimiser les performances des requêtes. Cela permet d'accélérer les opérations de recherche et d'agrégation, ce qui est essentiel pour les applications nécessitant des performances élevées (source : [site officiel MongoDB](https://www.mongodb.com/)).

* NodeJS


* Haute performance : Node.js est basé sur le moteur V8 de Google, ce qui lui confère des performances élevées. Il est capable de gérer de nombreuses connexions simultanées de manière asynchrone, ce qui le rend idéal pour les applications en temps réel (source : [site officiel Node.js](https://nodejs.org/)).

* Évolutivité : Node.js utilise une architecture basée sur des événements et des E/S non bloquantes, ce qui le rend particulièrement adapté pour créer des applications évolutives capable de gérer un grand nombre de demandes concurrentes (source : [site officiel Node.js](https://nodejs.org/)).


* Express

Rapidité de développement : Express.js est reconnu pour sa simplicité et sa rapidité de développement. Il fournit une structure de base pour le développement web, ce qui permet aux développeurs de se concentrer sur la logique métier plutôt que sur les détails techniques (source : [site officiel Express.js](https://expressjs.com/)).

Modularité : Express.js est modulaire et offre une grande flexibilité pour ajouter des fonctionnalités personnalisées. Cela permet aux développeurs de construire des applications web adaptées à leurs besoins spécifiques (source : [site officiel Express.js](https://expressjs.com/)).

Grande adoption : Express.js est l'un des frameworks web les plus populaires pour Node.js. Sa large adoption signifie qu'il dispose d'une grande communauté de développeurs, de nombreuses bibliothèques tierces et de ressources pour l'apprentissage (source : [site officiel Express.js](https://expressjs.com/)).


En résumé, MongoDB se démarque par sa modélisation flexible et son évolutivité horizontale vu que notre application est appélée à évoluer, Node.js par ses performances élevées et son évolutivité, et Express.js par sa rapidité de développement et sa modularité. Ces technologies ont été choisies pour leur pertinence dans la création d'applications modernes et évolutives, et elles ont une adoption significative dans l'industrie du développement web.



2. Diagrammes
![image](https://github.com/Martin-Hayot/Projet-Integration-2023/assets/93136077/649a2b61-ae79-41f0-aa6a-49b993434240)

2.1 Explication de la DB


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
