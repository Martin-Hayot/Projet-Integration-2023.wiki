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
MongoDB se démarque des bases de données relationnelles traditionnelles en offrant une modélisation flexible des données en utilisant des documents JSON (format BSON). Contrairement aux bases de données relationnelles qui nécessitent un schéma strict, MongoDB permet de stocker des données non structurées ou semi-structurées, ce qui est avantageux lorsque les besoins de l'application évoluent avec le temps

* NodeJS

* Express

1. Justification du choix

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
