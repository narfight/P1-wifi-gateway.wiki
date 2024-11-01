# Principes de l'interface

![Interface générale](https://github.com/user-attachments/assets/baa78909-4c10-491d-87b0-d5a4409e5f32)

## Les boutons

En règle générale, un bouton en rouge, tel que **Redémarrer** ou **Retour aux paramètres d'usine**, demande une confirmation car ce sont des actions "critiques".

## Statut en bas de page

![Statut en bas de page](https://github.com/user-attachments/assets/1e71a67e-ed60-4a37-8d0f-3f1ff872a449)

Vous pouvez voir à tout moment l'état de la connexion au serveur MQTT (si configuré) et l'état de la remontée d'informations sur le port P1. Ces valeurs sont actualisées en temps réel via AJAX.

# Données

## Valeurs mesurées

Affiche les dernières valeurs remontées par le port P1.

## Graphique sur 24h

Affiche les dernières 24 heures de consommation électrique.

![Graphique de consommation](https://github.com/user-attachments/assets/093b7457-73f1-4b13-becb-d509f2d0cf69)

# Wi-Fi et configuration du module

## Configuration

Permet de configurer l'ensemble des fonctionnalités du module (Telnet, JSON, Wi-Fi, etc.).

## Identifiant

Permet de définir un identifiant et un mot de passe pour protéger la modification des paramètres ainsi que l’accès au serveur Telnet.

## Mettre à jour le micrologiciel

Permet de mettre à jour le firmware vers une nouvelle version. Vous pouvez trouver les différentes versions sur la page des [releases](https://github.com/narfight/P1-wifi-gateway/releases).

## Redémarrer

Demande au module de redémarrer immédiatement.

## Retour aux paramètres d'usine

Réinitialise le module en supprimant les statistiques de consommation et la configuration. Voir [Réinitialiser le module en cas de blocage](./Réinitialiser-le-module-en-cas-de-blocage) pour plus de détails.
