# Manuel d'installation

## Dépendances

* Node.js avec npm 18.16.0
* git
* MongoDB

## Installation

### Téléchargement
```
git clone https://github.com/Martin-Hayot/Projet-Integration-2023
```
### Installation des dépendances frontend
Dans le répertoire `Projet-Integration-2023/g-sonde`, exécutez la commande :
```
npm i
```
### Installation des dépendances backend
Dans le répertoire `Projet-Integration-2023/backend`, exécutez la commande :
```
npm i
```
Si `nodemon` n'est pas installé, exécutez également :
```
npm i nodemon -g
```
### Application native

Pour faire fonctionner l'application native, l'installation d'`Android Studio` ou de `XCode` est requise.

# Initialisation et démarrage

## Fichier .env

Pour fonctionner, le frontend et le backend ont besoin de leurs fichiers `.env` respectifs.

### Fichier .env du frontend
Dans le répertoire `Projet-Integration-2023/g-sonde`, créez un fichier `.env` avec le contenu suivant :
```
VITE_URL_API=http://localhost:3001/api/
```

### Fichier .env du backend
Dans le répertoire `Projet-Integration-2023/backend`, créez un fichier `.env` avec le contenu suivant :
```
// Déclaration de la constante DATABASE_ACCESS qui permet de se connecter à la base de données MongoDB

DATABASE_ACCESS = "LE LIEN VERS VOTRE SERVEUR MONGODB"
ACCESS_TOKEN_SECRET = "VOTRE ACCESS TOKEN SECRET"
REFRESH_TOKEN_SECRET = "VOTRE REFRESH TOKEN SECRET"

FRONTEND_URL = "http://localhost:5173"

GOOGLE_CLIENT_ID = "VOTRE CLIENT ID"
GOOGLE_CLIENT_SECRET = "VOTRE CLIENT SECRET"
GOOGLE_OAUTH_REDIRECT_URL = "http://localhost:3001/api/auth/google/callback"
```
Ici, de nombreuses variables d'environnement sont secrètes et ne peuvent donc pas être partagées.

La création d'un serveur MongoDB est obligatoire, mais pas de panique, les tables se créeront en même temps que les requêtes.

## Démarrage du projet

### Partie web
Dans le répertoire du backend `Projet-Integration-2023/backend` ainsi que du frontend `Projet-Integration-2023/g-sonde`, exécutez la commande :
```
npm run dev
```
### Partie native
Pour la partie native, la façon la plus simple de faire fonctionner le projet est d'ouvrir l'IDE natif.

Pour Android :
```
ionic capacitor open android
```
Pour iOS :
```
ionic capacitor open ios
```