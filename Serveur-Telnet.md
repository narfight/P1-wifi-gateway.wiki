# Configuration

Dans le menu **Configuration**, dans la section **Paramètres Telnet**, cochez **Activer le port Telnet (23)** et cliquez sur **Sauvegarder**.

Au redémarrage du module, le port 23 sera en écoute pour une connexion.

# Connexion

Il est conseillé d'utiliser le programme [Putty](https://www.putty.org/) pour se connecter en Telnet.

> **Note** : Le module n'autorise que 5 connexions simultanées.

## Commandes

### `exit`
Ferme la connexion Telnet.

### `reboot`
Demande au module de redémarrer.

### `raw`
Affiche dans la console Telnet le dernier datagramme reçu sur le port P1 sans aucune modification.

### `help`
Affiche les commandes disponibles.

### `read`
Demande une lecture immédiate du datagramme sur le port P1.
