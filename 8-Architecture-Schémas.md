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
![image](https://github.com/Martin-Hayot/Projet-Integration-2023/assets/93136077/649a2b61-ae79-41f0-aa6a-49b993434240)

## Explication de la DB


### Explication du schéma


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