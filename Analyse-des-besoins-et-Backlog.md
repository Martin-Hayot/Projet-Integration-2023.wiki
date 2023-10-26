# [Description du Client](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/Analyse-des-besoins-et-Backlog#Description-du-client)
1. Présentation du client

Olivier Lambert possède un aquarium d'eau de mer depuis 15 ans. A possédé plusieurs aquariums d'eau douce. Papa de Samuel Lambert.

# [Contacts avec le client](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/Analyse-des-besoins-et-Backlog#Contacts-avec-le-client)
1. Organisation des interactions avec le client
2. Compte-rendu de tous les contacts avec le client

[prises de notes importantes, à mettre sur le wiki, même si brouillonnes, sous quelque forme que ce soit]

| Date | Eléments discutés | Feedback du client |
|--- | --- | --- | 
| 27/09 | Mise en place | Avancement dans les temps |
| 5/10 | Composant électronique | Très bien |
| 10/10 | Schémas et programmes | Avancement dans le temps correct |
| 20/10 | Schémas et achat par le client de composants de meilleure qualité | Avance correcte | 

# Description du Projet
1. Contexte
Le client possède un aquarium qui prends du temps et de l'argent pour vérifier la composition de l'eau de mer. Le client aimerait pouvoir, a l'aide d'un site internet ou de son téléphone, voir la concentration des différents éléments de son aquarium.

2. Description du besoin
Avoir un appareil qui permet de mesurer régulièrement la composition de l'eau en toute sécurité pour la flore et la faune marine. Le client doit faire toutes les mesures actuellement à la main, ce qui prends beaucoup de temps (et d'argent car chaque mesure consomme du produit).

3. Solution imaginée avec le client
Fabriquer une sonde gérée par un microcontroleur pour mesurer la composition de l'eau.


**Circuit électronique (20/09)**
![image](https://github.com/Martin-Hayot/Projet-Integration-2023/assets/92597536/ab20cd24-116f-42d5-9d3c-6dc85551f7e8)

4. Objectif / valeur ajoutée du projet pour le client

Avoir une appilcation mobile (Android et IOS) et un site web. Gagner du temps et de l'argent. Démarrer une entreprise pour la vente de ce poduit.

5. Contraintes

[technologies, demandes du client, performances, budgétaires, langues, documentation, planning, etc...]

6. Alternatives existantes

Pas de sonde connue créée sur le marché actuellement.
[avec comparaisons d'autres applications similaires existantes + mise en valeur de ce projet-ci]

7. Objectifs long terme de ce projet

Démmarage d'une entreprise a la fin du projet.
Coût de la sonde s'élevant a environ 50€ de composant et circuit intégré.

# Intégration

Ce projet intègre des composants électronique sous la forme d'une sonde qui transmet et reçoit des données par le biais de variations de tension électrique. 

Le projet intègre donc les cours d'électronique pour la partie logique de la sonde, des cours d'électronique analogique/digital pour le montage et l'utilisation qui composent de la sonde et du cours de traitement des signaux et données pour l'interprétation des résultats de la sonde. 

Tant le site web que l'application native dépend des informations fournies par cette sonde pour leur bon fonctionnement.

# [Conception de l'UI](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/Analyse-des-besoins-et-Backlog#Conception-de-lui)
1. Présentation des principes de conception UI/UX

[Explication de l'ergonomie de votre interface utilisateur, en référence aux principes vus au cours théorique]

2. Design

[Contraintes/choix du client, maquettes du site, polices/palettes choisies, ...]

# [Backlog](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/Analyse-des-besoins-et-Backlog#Backlog)

## Personas

* Visiteur : Une personne qui n’est pas encore enregistrée, navigant sur le site web/application.
* Utilisateur : Une personne qui utilise le site, qu’elle soit enregistrée ou pas
* Utilisateur enregistré : Une personne qui utilise le site disposant d’une sonde et d’un compte utilisateur connecté.
* Techinicien : Une personne qui traville directement sur la sonde et ses composants.

## Epics et US

[Pour Description voir backlog](https://github.com/users/Martin-Hayot/projects/2/views/1)
* Fonctionnalité générique a un site web
  * En tant qu’utilisateur, je souhaite être accueilli sur une page d'accueil afin d’être présenté l’utilisation du projet.
  * En tant qu’utilisateur, je souhaite avoir une barre de navigation afin de rendre la navigation du site plus facile.
  * En tant qu’utilisateur, je souhaite être informé des règles RGPD afin de savoir comment mes données sont utilisées et stockées.
  * En tant qu’utilisateur, je souhaite avoir une page “à propos” afin de connaître des informations sur le site.
* Interprétation des mesures
  * En tant qu’utilisateur enregistré, je souhaite connaître l’état de l’eau de mon aquarium afin de pouvoir ajuster la quantité de certains éléments qui le compose.
    * En tant qu’utilisateur enregistré, je souhaite avoir un pourcentage qui me permette de connaître rapidement l’état de l’eau pour connaître l’état général.
    * En tant qu’utilisateur enregistré, je souhaite avoir pour chaque composant, un graphique reprenant le niveau de celui-ci pour savoir quel composant je dois rajouter dans l’aquarium.
  * En tant qu’utilisateur enregistré, je souhaite avoir un historique de l’état de l’eau de mon aquarium afin de comprendre certains problèmes rencontrés.
  * En tant qu’utilisateur enregistré, je souhaite avoir un graphique reprenant l’historique 
  * En tant qu’utilisateur enregistré, j’aimerais pouvoir partager les données de mon aquarium sur un forum pour recevoir des avis et me permettre de mieux comprendre celles-ci.
  * En tant qu’utilisateur enregistré, j’aimerais savoir comment avoir un aquarium qui est en bonne santé et quels sont les bénéfices de chaque composant de l’eau pour mieux interpréter les données.
* Lien entre sondes et Base de données
  * En tant qu’utilisateur enregistré, je souhaite avoir accès aux données de la sonde sur mon appareil afin de consulter les résultats.
  * En tant qu’utilisateur enregistré, je souhaite pouvoir envoyer mes données de mon appareil au serveur afin de pouvoir consulter les résultats. 
Réalisation d’une interface web pour utiliser la solution
  * En tant qu’utilisateur enregistré, je souhaite visualiser les résultats de ma demande afin de bien comprendre les résultats.
  * En tant qu’utilisateur enregistré, je souhaite pouvoir avoir un dashboard comportant des graphiques et des données synthétisées pour mieux analyser celles-ci.
* Réalisation de l’application mobile
  * En tant qu’utilisateur enregistré, je souhaite visualiser les résultats de ma demande afin de bien comprendre les résultats.
Envoie des données
  * En tant qu’utilisateur enregistré, je souhaite recevoir les résultats afin de les traiter (mails, notifs).
  * En tant que visiteur, je souhaite avoir un compte afin d’avoir accès à toutes mes données sur mes appareils.













































