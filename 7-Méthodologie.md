# [Organisation du groupe](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/6-Technologies#Organisation-du-groupe)

Nous avons essayé d'être le plus agile possible dans l'organisation du groupe, c'est-à-dire que chaque membre du projet travaillait à son rythme. Pour communiquer, nous avons utilisé `Discord`, qui permet de communiquer de manière écrite comme orale. Dès que nous avions une question ou une communication à faire, nous le mettions sur `Discord`. Les réunions étaient, pour la plupart du temps, deux fois par semaine, une le mercredi et une le dimanche.

Toutes les informations sensibles du projet, telles que les accès à la base de données, sont transmises dans un fichier `.env` partagé sur notre serveur privé Discord.



# [Outils utilises](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/6-Technologies#outils-utilises)
## [Git](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/6-Technologies#git)

Pour l'utilisation de Git et de GitHub, nous avons respecté ces conventions :

* La branche principale est "main" et la branche de développement est "develop". Il est obligatoire de créer une pull request pour ajouter du code à ces branches.
  
* Une nouvelle branche doit être créée pour les User Stories (US), les tâches techniques, les corrections (Fix) et les refactorisations.

* Une pull request doit être créée pour fusionner une nouvelle branche dans "main" ou "develop".

* Lors de l'ouverture d'une pull request, et ce pour chaque modification apportée par la suite, tant que la pull request n'est pas mergée, les tests sont initiés et lancés par GitHub Actions. La pull request reste bloquée tant que les tests ne sont pas passés.

* Au minimum, un reviewer doit approuver la pull request pour qu'elle soit mergée.

* Tous les commits doivent être regroupés en un seul, et l'historique de la nouvelle branche doit être identique à celui de "develop", plus le commit regroupé. Ceci permet d'avoir un historique Git linéaire sans tous les commits superflus du développement.

## [Gestionnaire de tâches](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/6-Technologies#gestionnaire-de-tâches)

Nous avons choisi d'utiliser GitHub Actions.

GitHub Actions nous permet d'avoir un tableau `Kanban` où les tâches peuvent être attribuées directement à une personne via son compte GitHub. GitHub Actions a comme autre avantage d'être directement intégré dans GitHub, ce qui élimine déjà un site tiers et de proposer plusieurs types d'affichage des tâches.

Pour la vélocité, nous avons choisi de travailler avec des points qui sont de 1, 2, 3, 10, 20, 50 et 100, car ceux-ci nous semblaient être les plus adaptés à notre projet (beaucoup de grosses tâches de 20 ou 50 et 100 pour les tâches en rapport avec la sonde faites par Samuel, qui sont expérimentales et donc impossibles à calculer).

## [Outils de développement](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/6-Technologies#outils-de-développement)

Nous avons utilisé `VSCode` comme IDE car, grâce à ces nombreuses extensions et son intégration de Github, il nous rend la vie bien plus simple.

Voici les extensions `VSCode` utilisées :
* Ionic, qui nous permet de lancer le serveur local de développement, de compiler le projet pour le web, Androi et IOS et d'avoir des aides et de la documentation par apport a notre framework frontend.
* Prettier, pour formatter notre code.

Pour les libraires de test, nous avons utilisé : 
* superTest, pour les tests backend.
* Vitest, pour les tests front.
* Cypress, pour les tests e2e.

## [Autres outils](https://github.com/Martin-Hayot/Projet-Integration-2023/wiki/6-Technologies#autres-outils)
 
* DrawIO et Whimsical, pour faire les schémas.
* Clockify, comme gestionnaire de temps.
* Figma, pour les maquettes.