# [Compétences](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/Intégration#Conpétences)
* Electronique
* Sécurité
* Développement
* Gestion de projet 
* Gestion de données
* Réseau


# Sonde aquarium
## [Schémas logiques](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/Intégration#Schémas-logiques)


## [Problèmes rencontrés](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/Intégration#Problèmes-rencontrés)

[Liens vers un document google doc avec les problèmes  de la sonde rencontrés](https://docs.google.com/document/d/1WZ1pL-XAhpqG0JJ_tg6a7hokj7bO9IhJm1mDZTas31w/edit?usp=sharing)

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
