# Déploiement
## CI/CD
Le déploiement continu est assuré par Github actions, celui-ci nous permet de lier notre repository à notre serveur pour y mettre tous les changements et nouveauté de notre projet de manière automatique.

Le fichier de configuration peut être trouvé [ici](https://github.com/Martin-Hayot/Projet-Integration-2023/blob/Develop/.github/workflows/main.yml).

## Il effectue ces étapes : 

### Backend
- On commence par aller dans le dossier backend
- On crée le fichier .env
- On ajoute les variables d'environnement dans le fichier .env
- On installe les dépendances
- pm2 est un process manager qui permet de gérer les processus nodejs
- On stoppe le processus pm2 qui est l'ancienne instance du backend
- On démarre le processus pm2 avec les nouveaux fichiers du backend
- On sauvegarde le processus pm2
### Frontend
- On va dans le dossier src du frontend
- On supprime le dossier tests/ qui est inutile en production et qui créait un bug de compilation à cause de la librairie jest
- On va dans le dossier racine du frontend
- On installe les dépendances en sudo, car la dépendance vite est [bugger](https://github.com/vitejs/vite/issues/13775) sur linux et au niveau de ces symboliques, sudo permet d'installer le package là où vite l'attend
- On build le frontend
- Une fois le projet build, on supprime le node_modules car ce fichier a été créé avec les droits root, ça veut dire que github actions ne peut pas les supprimer quand il fera son checkout
- On copie les fichiers buildés dans un autre répertoire pour rendre le site toujours disponible même si le build crash
- On redémarre le serveur nginx pour qu'il utilise les nouveaux fichiers du front que l'on vient de build

# Tests automatiques
Les tests automatiques sont assurés par Github actions et sont executer lors d'une pull request, et ce, pour chaque modification apportée par la suite. Tant que la pull request n'est pas mergée, les tests lancés par GitHub Actions bloquent la pull request tant que les tests ne sont pas passés.

Le fichier de configuration peut être trouvé [ici](https://github.com/Martin-Hayot/Projet-Integration-2023/blob/Develop/.github/workflows/test.yml).

Il permet de : créé une machine ubuntu temporaire, lui transmettre les variables d'environnement, d'installer les dépendances du projet et de lancer les test de la manière qu'ils ont été indiqués dans le fichier [package.json](https://github.com/Martin-Hayot/Projet-Integration-2023/blob/Develop/backend/package.json).