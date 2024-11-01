# Activation du serveur Telnet

Dans le menu **Configuration**, dans la section **Paramètres Telnet**, cochez **Activer le port Telnet (23)** et cliquez sur **Sauvegarder**.

Vous avez la possibilité d'afficher les messages de log en activant l'option **Debug via Telnet ?**

Au redémarrage du module, le port 23 sera en écoute pour une connexion.

# Connexion

Il est conseillé d'utiliser le programme [Putty](https://www.putty.org/) pour se connecter en Telnet.

> **Note** : Le module n'autorise que 5 connexions simultanées.

> **Note** : Après 5 minutes d'inactivité, le module déconnecte le client Telnet.

## Commandes

### `exit`
Ferme la connexion Telnet.

### `help`
Affiche les commandes disponibles.

### `raw`
Affiche dans la console Telnet le dernier datagramme reçu sur le port P1 sans aucune modification.

### `read`
Demande une lecture immédiate du datagramme sur le port P1.

### `reboot`
Demande au module de redémarrer.
