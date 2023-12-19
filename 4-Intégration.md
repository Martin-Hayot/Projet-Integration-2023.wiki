# [Compétences](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/4-Intégration#Conpétences)

- Electronique
- Sécurité
- Développement
- Gestion de projet
- Gestion de données
- Réseau

# Sonde aquarium

## [Schémas logiques](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/4-Intégration#Schémas-logiques)

Au début du projet, on comptais partir sur le schéma si dessous :

- <img src="https://github.com/Martin-Hayot/Projet-Integration-2023/assets/92597536/32fdd49c-7978-4137-8881-289d3e887f29" width="700">

1. Sur la pin D3 de l'Arduino, il y a le signal carré qui sort.
2. Il passe dans un diviseur de tension qui réduit le signal carré qui était de 5V à un signal carré de 1V. On divise le signal à 1V pour éviter que le
   signal électrique fasse une électrolyse de l'eau.
3. Il passe dans un suiveur de tension créé avec un amplificateur opérationel.
4. Le signal carré divisé passe ensuite dans la sonde.
5. Le signal est par après réamplifier à 5V pour plus de précision lors de la mesure sur la pin A2 de l'Arduino.
6. Mesure du signal par l'Arduino sur sa pin A3.

- <img src="https://github.com/Martin-Hayot/Projet-Integration-2023/assets/92374656/9ba329ff-ac94-44d9-9f7a-4795747d6318" width="700">

  - Ajout depuis le dernier circuit :
    - La différence de potentiel aux bornes de la sonde est de 0.5V.

- <img src="https://github.com/Martin-Hayot/Projet-Integration-2023/assets/92597536/ec85a1e1-24de-42ed-b7ee-56fa143ddd21" width="700">

  - Ajout depuis le dernier circuit :
    - Ajout d'un composant (**ICL7660**) qui permet de récupérer une tension négative en sortie pour alimenter l'aop en -5V +5V.
    - Changement du diviseur résistif par un diviseur de tension capacitif.

- <img src="https://github.com/Martin-Hayot/Projet-Integration-2023/assets/92597536/cc438be8-e393-4236-9730-1ff58509d92c" width="700">

  - Ajout depuis le dernier circuit :
    - Changement de l'aop (**NE5532**) par un AOP fabriqué pour fonctionner avec les hautes fréquences (**AD8092**)

## [Problèmes rencontrés](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/4-Intégration#Problèmes-rencontrés)

[Liens vers un document google doc avec les problèmes de la sonde rencontrés](https://docs.google.com/document/d/1WZ1pL-XAhpqG0JJ_tg6a7hokj7bO9IhJm1mDZTas31w/edit?usp=sharing)

# Evolution des composant électroniques

- Microcontroleur :

  Utilisé pour générer des signaux carré a fréquences variables.

  - Aduino Nano : Pas de puce WIFI.

- Amplificateur opérationel (**AOP**) :

  Utilisé pour amplifé et permettre aux signaux de ne pas se dégrader.

  - _NE5532P_ : N'est pas adapté aux hautes fréquences et réduisait la qualité du signal.
  - _TL3472_ : Malgré la documentation, n'arrive pas a suivre à de aussi hautes fréquences.
  - _AD8092_ : AOP utilisable en hautes fréquences qui ne réduit pas la qualité du signal.

- Résistances :

  Permet aux signaux d'être divisé et donc de définir une amplifitude choisie pour les signaux.

  - _Résistances à film métalique_ : Création d'inductances parasites dans le circuit due aux hautes fréquences.
  - _Résistances SMD hautes fréquences_ : Utilisable en hautes fréquences sans créer d'inductances.
