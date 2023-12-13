# Testing

## Test unitaires + code covergae

- Pour les tests frontend, nous avons utilisé `vitest` qui est la librairie de test par défaut dans les projets `ionic`, nos tests sont visibles [ici](https://github.com/Martin-Hayot/Projet-Integration-2023/tree/Develop/g-sonde/src/tests).
- Pour les tests backend, nous avons utilisé `supertest` qui nous permet de créé très facilement une "fause" DB temporaire pour tester nos requêtes, nos tests sont visibles [ici](https://github.com/Martin-Hayot/Projet-Integration-2023/tree/Develop/backend/tests).

## Tests d'intégration

Pour que vérifier que la sonde communique avec le backend, on a créé un circuit qui, lorsqu'on appuie sur un bouton, envoie des données depuis la sonde dans la base de données.

## Tests End 2 End

- Pour les tests end-to-end, nous avons utilisé `cypress` qui est une librairie de test end-to-end très utilisée, nos tests sont visibles [ici](https://github.com/Martin-Hayot/Projet-Integration-2023/tree/Develop/g-sonde/cypress/e2e).

## Tests physiques

Pour tester la sonde, on l'a plongé dans l'eau et analysé les données reçues. Voici certains tests effectué le long du projet sur le circuit électronique de la sonde, ils sont [ici](https://docs.google.com/document/d/1WZ1pL-XAhpqG0JJ_tg6a7hokj7bO9IhJm1mDZTas31w/edit?usp=sharing).

## Bilan (Qu'avez-vous réalisé comme tests ? Quand ? Comment ? De Quel type ? Que lest votre point de vue ? )

Nous avons réalisés plusieurs tests du coté frontend et backend. Lors d'une Pull Request, il n'est possible d'accepter cette dernière seulement lorsque tous les tests créé par le développeur réussissent.
