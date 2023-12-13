### [Sécurisation](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/10-Sécurité#sécurisation)

## Schéma de sécurité pour l'authentification
![untitled](https://github.com/Martin-Hayot/Projet-Integration-2023/assets/116266177/1a265135-55c8-4e8c-b93e-4f69e6aeda3e)

## [Analyse de la sécurité](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/10-Sécurité#analyse-de-la-sécurité)
### [Biens à protéger](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/10-Sécurité#biens-%C3%A0-protéger)
Les biens à protéger : 
- Les clés secrètes pour l'authentification ou la db qui doivent être stockées dans un endroit sécurisé et ne devraient pas se trouver en clair sur github.
- la DB
- et le serveur
### [Risques](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/10-Sécurité#risques)

Pour les clés secrètes:
- Mot de passe du vps est cracké et le hacker trouve les clés qui crée les accessToken et les refreshToken. Probabilité moyenne. Il faudrait changer très rapidement les clés sur le serveur pour la sécurité des données de nos utilisateurs.
- Quelqu'un envoie par inadvertance les clés sur github. Probabilité faible. Même danger qu'au dessus.

Pour la db: 

- url vers la db qui fuite par les clés secrètes. Probabilité faible. Migrer vers une autre db.
- url db découvert par un hacker. Probabilité très faible. Migrer vers une autre db.

Pour le serveur: 

- Mot de passe du serveur cracké. Probabilité faible. Changer le mdp d'accès.
- Des bots attaque le serveur (DDOS) et envoie plein de requête pour faire crasher le serveur. Le serveur pourrait crasher et il y aurait donc un downtime dans l'application.

### [Contre-mesures](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/10-Sécurité#contre-mesures)
[Pour chaque menace identifiée plus haut, quelle(s) contre-mesure(s) pourrait-on mettre en place? Indiquez si vous l'avez implémentée ou non, et si oui : comment? Décrivez brièvement les configurations mises en place.]
- S'il y a une attaque ddos, nous en serons protégés car nous avons mis en place un système de rate limiter qui block l'adresse ip après un certain nombre de requête dans un laps de temps précis.
- Les clés secrètes sont stockés dans un endroit sécurisé et prévu par github pour cela.

### [Suivi de la sécurisation](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/10-Sécurité#suivi-de-la-sécurisation)
Nous utilisons pm2 qui permet de relancer le serveur web s'il crash et il y a un système de log intégré.

## [Validation de la sécurité](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/10-Sécurité#validation-de-la-sécurité)
[Avez-vous utilisé des outils de vérification de la sécurité de votre application? Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe? ]
non.

### [Bilan de la sécurisation](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/Déploiement-et-Sécurisation#bilan-de-la-sécurisation)
[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi?]

Oui la sécurité mise en place est suffisante. Nous ne traitons d'aucune données sensibles. La sonde ne peut recevoir aucune commande et ne fait qu'envoyer donc cela ne permet pas d'en prendre le contrôle pour des fins malveillante.
Il n'y a pas de paiements ou de commandes, toutes les actions faisable sur le sites n'ont que très peu de conséquence et tout est rattrapable.