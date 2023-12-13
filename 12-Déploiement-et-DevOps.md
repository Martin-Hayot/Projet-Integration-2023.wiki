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
- On stop le processus pm2 qui est l'ancienne instance du backend
- On démarre le processus pm2 avec les nouveaux fichiers du backend
- On sauvegarde le processus pm2
### Frontend
- On va dans le dossier src du frontend
- On supprime le dossier tests/ qui est inutile en production et qui créé un bug de compilation à cause de la librairie jest
- On va dans le dossier racine du frontend
- On installe les dépendances en sudo car la dépendance vite est [bugger](https://github.com/vitejs/vite/issues/13775) sur linux et au niveau de ces syboliques, sudo permet d'installer le package là où vite l'attend
- On build le frontend
- Une fois le projet build, on supprime le node_modules car ce fichier a été créé avec les droits root, ça veut dire que github actions ne peut pas les supprimer quand il fera son checkout
- On redémarre le serveur nginx pour qu'il utilise les nouveaux fichiers du front que l'on vient de build