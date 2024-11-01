# Principes de l'interface
![image](https://github.com/user-attachments/assets/baa78909-4c10-491d-87b0-d5a4409e5f32)
## Les boutons
En règle général, un bouton en rouge comme **Redémarrer** ou **Retour aux paramètres d'usine** demande une confirmation car ce sont des actions "critiques"
## Statu en bas de page
![image](https://github.com/user-attachments/assets/1e71a67e-ed60-4a37-8d0f-3f1ff872a449)

Vous pouvez voir à tout moment l'état de la connexion au serveur MQTT (si configuré) et de la remontée d'information sur le port P1. Ces valeurs sont actualisée en temps réel en AJAX
# Données
## Valeurs mesurées
Permet d'afficher les dernières valeur remontée par le P1
## Graphique sur 24h
Affiche les 24h dernières heure de consommation électrique
![image](https://github.com/user-attachments/assets/093b7457-73f1-4b13-becb-d509f2d0cf69)

# Wifi et configuration du module
## Configuration
Permet de configurer l'enssemble des fonctionnalitées du module (Telnet, Json, Wifi, ...)
## Identifiant
Permet de définir un login et un mot de passe afin de protéger la modification des paramètres ainsi que l’accès au serveur Telnet
## Mettre à jour le micrologiciel
Permet de mettre à jour le firmware vers une autre version. Vous pouvez trouver les différentes version sur la page des [releases](https://github.com/narfight/P1-wifi-gateway/releases)