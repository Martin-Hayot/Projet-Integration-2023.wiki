# Testing

## Test unitaires + code covergae

- Pour les tests frontend, nous avons utilisé `vitest` qui est la librairie de test par défaut dans les projets `ionic`, nos tests sont visibles [ici](https://github.com/Martin-Hayot/Projet-Integration-2023/tree/Develop/g-sonde/src/tests).
- Pour les tests backend, nous avons utilisé `supertest` qui nous permet de créé très facilement une "fause" DB temporaire pour tester nos requêtes, nos tests sont visibles [ici](https://github.com/Martin-Hayot/Projet-Integration-2023/tree/Develop/backend/tests).

### Frontend

- Test de la page [App](https://github.com/Martin-Hayot/Projet-Integration-2023/blob/Develop/g-sonde/src/tests/App.test.tsx), nous testons que la page s'affichent correctement.

- Test de la page [CategoryManager](https://github.com/Martin-Hayot/Projet-Integration-2023/blob/Develop/g-sonde/src/tests/pages/CategoryManager.test.tsx), nous testons que la page s'affichent correctement.

- Test de la page [ContactUs](https://github.com/Martin-Hayot/Projet-Integration-2023/blob/Develop/g-sonde/src/tests/pages/ContactUs.test.tsx), nous testons que la page s'affichent correctement.

- Test de la page [DashboardPage](https://github.com/Martin-Hayot/Projet-Integration-2023/blob/Develop/g-sonde/src/tests/pages/DashboardPage.test.tsx), nous testons que la page s'affichent correctement.

- Test de la page [Profile](https://github.com/Martin-Hayot/Projet-Integration-2023/blob/Develop/g-sonde/src/tests/pages/Profile.test.tsx), nous testons que la page s'affichent correctement.

- Test de la page [TicketsViewer](https://github.com/Martin-Hayot/Projet-Integration-2023/blob/Develop/g-sonde/src/tests/pages/TicketsViewer.test.tsx), nous testons que la page s'affichent correctement.

- Test de la page [UserTicketsManager](https://github.com/Martin-Hayot/Projet-Integration-2023/blob/Develop/g-sonde/src/tests/pages/UserTicketsManager.test.tsx), nous testons que la page s'affichent correctement.

- Test du composant [LineChart](https://github.com/Martin-Hayot/Projet-Integration-2023/blob/Develop/g-sonde/src/tests/LineChart.test.tsx), nous testons que les composants graphiques s'affichent correctement avec les données cohérentes qui lui sont données.

- Test du composant [CategoryCard](https://github.com/Martin-Hayot/Projet-Integration-2023/blob/Develop/g-sonde/src/tests/components/CategoryCard.test.tsx), nous testons que les composants graphiques s'affichent correctement avec les données cohérentes qui lui sont données.

- Test du composant [Menu](https://github.com/Martin-Hayot/Projet-Integration-2023/blob/Develop/g-sonde/src/tests/components/Menu.test.tsx), nous testons que le composant s'affichent correctement.

- Test du composant [Popup](https://github.com/Martin-Hayot/Projet-Integration-2023/blob/Develop/g-sonde/src/tests/components/Popup.test.tsx), nous testons que les composants graphiques s'affichent correctement avec les données cohérentes qui lui sont données.

- Test du composant [Ticket](https://github.com/Martin-Hayot/Projet-Integration-2023/blob/Develop/g-sonde/src/tests/components/Ticket.test.tsx), nous testons que les composants graphiques s'affichent correctement avec les données cohérentes qui lui sont données.

- Test du composant [UserProvider](https://github.com/Martin-Hayot/Projet-Integration-2023/blob/Develop/g-sonde/src/tests/components/UserProvider.test.tsx), nous testons que le composant s'affichent correctement.

### Backend

Pour chacun des [tests backend](https://github.com/Martin-Hayot/Projet-Integration-2023/tree/Develop/backend/tests), Les codes de retour et les données reçues sont testés afin de vérifier s'ils correspondent bien à ceux auxquels nous nous attendons. Nous effectuons également des tests de sécurité sur nos routes où une identification est requise.

## Tests d'intégration

Pour que vérifier que la sonde communique avec le backend, on a créé un circuit qui, lorsqu'on appuie sur un bouton, envoie des données depuis la sonde dans la base de données.

## Tests End 2 End

- Pour les tests end-to-end, nous avons utilisé `cypress` qui est une librairie de test end-to-end très utilisée, nos tests sont visibles [ici](https://github.com/Martin-Hayot/Projet-Integration-2023/tree/Develop/g-sonde/cypress/e2e).

## Tests physiques

Pour tester la sonde, on l'a plongé dans l'eau et analysé les données reçues. Voici certains tests effectué le long du projet sur le circuit électronique de la sonde, ils sont [ici](https://docs.google.com/document/d/1WZ1pL-XAhpqG0JJ_tg6a7hokj7bO9IhJm1mDZTas31w/edit?usp=sharing).

## Bilan (Qu'avez-vous réalisé comme tests ? Quand ? Comment ? De Quel type ? Que lest votre point de vue ? )

Nous avons réalisés plusieurs tests du coté frontend et backend. Lors d'une Pull Request, il n'est possible d'accepter cette dernière seulement lorsque tous les tests créé par le développeur réussissent.
