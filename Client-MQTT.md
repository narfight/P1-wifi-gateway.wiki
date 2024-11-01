# Client MQTT

Le module peu utiliser le protocole MQTT pour envoyer des données à un serveur MQTT. Dans le menu **Configuration**, dans la section **Paramètres MQTT**, cochez **Activer le protocole MQTT ?** et cliquez sur **Sauvegarder**.

## Champs de configuration

### Activer le protocole MQTT ?
Ce champ permet d’activer ou de désactiver l’utilisation du protocole MQTT. Cochez cette option si vous souhaitez que le module envoie des données via MQTT.

### Adresse IP du serveur MQTT
Saisissez l’adresse IP du serveur MQTT auquel le module doit se connecter. Par exemple : `192.168.1.10`.

### Port du serveur MQTT
Entrez le port sur lequel le serveur MQTT est en écoute. Le port par défaut pour MQTT est `1883`. Vérifiez la configuration de votre serveur pour confirmer ce port.

### Utilisateur MQTT
Indiquez ici le nom d’utilisateur requis pour l’authentification auprès du serveur MQTT. Ce champ est optionnel si votre serveur MQTT ne nécessite pas d’authentification.

### Mot de passe MQTT
Saisissez le mot de passe associé à l’utilisateur MQTT. Ce champ est également optionnel si votre serveur MQTT ne nécessite pas de mot de passe.

### Rubrique racine MQTT
Définissez la rubrique racine (ou "topic") sous laquelle le module publiera ses messages MQTT. Cela permet d’organiser les messages dans le serveur MQTT.
> **Important :** Il est plus que conseillé de garder **dsmr** pour la compatibilité avec la procédure d’écrite plus loin pour Home Assistant

### Debug via MQTT ?
Si cette option est activée, les informations de débogage seront également envoyées via MQTT, ce qui peut être utile pour surveiller le fonctionnement du module et diagnostiquer d’éventuels problèmes.