# Architecture du projet
![Architecture](https://github.com/Martin-Hayot/Projet-Integration-2023/assets/92374656/0a3c79a1-d354-457b-b604-59f2ae0f0adf)

[Schéma représentant l'architecture de l'application Web]

[Explication textuelle du schéma]

[ Toute information technique utile au projet.]

[ Pour rappel :

- Le wiki contient un schéma de l'architecture du projet, représentant les différents éléments qui interagissent. Le schéma est clair et légendé.
- Le schéma d'architecture est accompagné d'un texte explicatif indiquant comment les éléments interagissent.
- Sur base du schéma, le texte explique comment les demandes des clients sont traitées, depuis l'action de l'utilisateur jusqu'à l'effet de cette action sur la page web, en passant par les différents éléments du backend.
]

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