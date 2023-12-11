# Nom de domaine
Pour ce projet, nous avons acheter le nom de domaine [g-sonde.online](g-sonde.online) chez OVH pour 1€21, ce nom de domaine nous permet de générer les certificats SSL requis pour mettre en place la sécuriter HTTPS sur notre frontend et backend.

# Serveurs
## Frontend et backend
Le frontend et le backend fonctionne tout les deux sur le même serveur hébergé par OVH à Francfort, Allemagne.
Ce seuveur dispose d'un coeur et de deux gigaoctet de RAM pour le prix de 5€ par mois.
## DB
Le serveur de DB lui est héberger sur les serveurs de google par MongoDB.

# Technologie d'hébergement
## Frontend
Nous utilisons Nginx comme webserver, il est installer sur le VPS comme un service et écoute sur le port TCP 443.
Nginx est surement le meilleur websever du moment, il est extrèmement rapide et est la solution préféré avec les projets de type Ionic/React.
 