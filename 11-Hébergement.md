# Serveurs
## Frontend et backend
Le frontend et le backend fonctionne tous les deux sur le même serveur hébergé par OVH à Francfort, Allemagne.
Ce serveur dispose d'un cœur et de deux gigaoctets de RAM pour le prix de 4,24€ par mois.
## DB
Le serveur de DB lui est hébergé sur les serveurs de Google par MongoDB de manière gratuite.

# Technologie d'hébergement
## Frontend
Nous utilisons Nginx comme webserver, il est installé sur le VPS comme un service et écoute sur le port TCP 443.
Nginx est surement le meilleur websever du moment, il est extrêmement rapide et est la solution préférée avec les projets de type Ionic/React.
## Backend
Le serveur nodejs note fonctionne grâce à [pm2](https://pm2.keymetrics.io/), celui-ci permet de gérer un backend nodejs de manière professionnelle. Il intègre un système de monitoring, de log, une gestion des crashes automatique et surtout, permet de démarrer un serveur nodejs comme un service système qui écoute sur le port TCP 3001.

# Nom de domaine
Pour ce projet, nous avons acheté le nom de domaine [g-sonde.online](g-sonde.online) chez OVH pour 1,21€, ce nom de domaine nous permet de générer les certificats SSL requis pour mettre en place la sécurité HTTPS sur notre frontend et backend.
## Certificats
Pour générer les certificats, nous avons utilisé [Certbot](https://certbot.eff.org/), celui-ci permet de recevoir les certificats SSL gratuitement et rapidement. Les étapes pour recevoir les certificats ont été d'installer et lancer Certbot sur le serveur, de renseigner le nom de domaine lier à ce serveur, puis Certbot nous donne un string qui doit être accessible depuis l'adresse renseigner précédemment grâce à un petit serveur nodejs. Une fois que le serveur est créé et que Certbot a pu, de cette manière, vérifier que le serveur nous appartient bien, il nous génère les certificats valide.