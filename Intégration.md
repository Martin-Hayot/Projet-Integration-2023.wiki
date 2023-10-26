# [Compétences](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/Intégration#Conpétences)
* Electronique
* Sécurité


# Sonde aquarium
## [Schémas logiques](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/Intégration#Schémas-logiques)
Au début du projet, on comptais partir sur le schéma si dessous : 
![image](https://github.com/Martin-Hayot/Projet-Integration-2023/assets/92374656/9ba329ff-ac94-44d9-9f7a-4795747d6318)

### Explication du schéma
- Sur la pin D3 de l'Arduino, il y a le signal carré qui sort. Il passe dans un diviseur de tension qui reduit le signal carré qui était de 5V a un signal carré de 1V. On divise le signal à 1V pour éviter que le signal électrique fasse une électrolyse de l'eau. Il passe dans un suiveur de tension créé avec un amplificateur opérationel. Le signal carré passe ensuite dans la sonde, qui est par après réamplifier a 5V pour plus de précision lors de la mesure sur la pin A2 de l'Arduino.


Au fur et à mesure de l'avancement du projet, on s'est rendu compte que ce n'étais pas la bonne solution. Voici les différentes parties du nouveau circuit : 


## [Problèmes rencontrés](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/Intégration#Problèmes-rencontrés)

[Document avec plusieurs problèmes expliqués](https://docs.google.com/document/d/1WZ1pL-XAhpqG0JJ_tg6a7hokj7bO9IhJm1mDZTas31w/edit?usp=sharing)

![image](https://github.com/Martin-Hayot/Projet-Integration-2023/assets/92374656/3b60dc3a-ea12-4c6f-8de8-b786c6c7d0f5)

_Problème à cause de l'amplificateur opérationnel pas fait pour être à 1Mhz_

![image](https://github.com/Martin-Hayot/Projet-Integration-2023/assets/92374656/a2e6674f-86d2-480c-b1d9-0a5350261114)

_Pas de problème à 1Khz_

# Evolution des composant électroniques
- Microcontroleur
  - Aduino Nano : Pas de puce WIFI
- Amplificateur opérationel (**AOP**) 
  - _NE5532P_ : N'est pas adapté aux hautes fréquences et réduisait la qualité du signal.
  - _TL3472_ : Malgré la documentation, n'arrive pas a suivre à de aussi hautes fréquences.
  - _AD8092_ : AOP utilisable en hautes fréquences qui ne réduit pas la qualité du signal.
- Résistances 
  - _Résistances à film métalique_ : Création d'inductances parasites dans le circuit due aux hautes fréquences.
  - _Résistances SMD hautes fréquences_ : Utilisable en hautes fréquences sans créer d'inductances.
