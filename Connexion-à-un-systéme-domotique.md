# Home Assistant
Pour utiliser le module avec Home Assistant, vous devez avoir un serveur MQTT qui tourne et qui est déjà configurer dans Home Assistant ([Home Assistant MQTT documentation](https://www.home-assistant.io/integrations/mqtt/)).
## en utilisant l'intégration DSMR Reader (conseillé)
> **Note** : Page de référence de DSM Reader : https://www.home-assistant.io/integrations/dsmr_reader

Le plus simple est d'installer l'intégration **DSMR Reader** dans votre Home Assistant en [cliquant ici](https://my.home-assistant.io/redirect/config_flow_start?domain=dsmr_reader).

Une fois l'intégration est installée, il faut l'ajouter à la configuration pour obtenir ce résultat :

![image](https://github.com/user-attachments/assets/ac496945-25e6-44f3-9696-ae73e2d0c25d)

Le module **DSMR Reader** va scruter le serveur MQTT à la recherche de "dsmr" à la racine. C'est pour cela qu'il est conseillé de laisser **dsmr** comme configuration de topic dans le MQTT

## en utilisant un fichier de configuration yaml
Vous êtes obligé d'avoir le MQTT installé sur votre Home Assistant. Vous pouvez placer le fichier [mqtt-P1Meter.yaml](https://github.com/narfight/P1-wifi-gateway/blob/main/Documentation/Home%20Assistant/mqtt-P1Meter.yaml) à coté de **configuration.yaml** et modifier votre **configuration.yaml** pour ajouter tout en bas du fichier `mqtt: !include mqtt-P1Meter.yaml`

# Domoticz

> **Note** : Domoticz n'est pas la solution recommandée. Le module n'est pas testé sur cette plateforme, et aucun développement spécifique n'est prévu.

## Configuration dans Domoticz

1. Ouvrez Domoticz et allez dans **Configuration** --> **Hardware**.
2. **Si vous n'avez pas déjà un Dummy device** : Ajoutez un périphérique **Dummy (Does nothing, use for virtual switches only)**.

   ![Ajouter un Dummy](https://github.com/user-attachments/assets/857daaf1-0688-4afd-b5fd-6316f89a6192)

3. Cliquez sur **Create Virtual Sensors**.

   ![Créer des capteurs virtuels](https://github.com/user-attachments/assets/60491cf6-15ad-4b63-95dd-fa4410874739)

4. Ajoutez un capteur de type "Gas" pour les relevés de gaz.

   ![Capteur Gaz](https://github.com/user-attachments/assets/368412d3-f737-4e82-99d1-94a26837cd1d)

5. Ajoutez un capteur de type "P1 Smart Meter (Electric)" pour les relevés électriques.

   ![Capteur Électricité](https://github.com/user-attachments/assets/a4cfe6ef-c3e4-4358-a0e1-a676522e7ae1)

6. Prenez note des Idx des capteurs créés dans Domoticz pour les renseigner dans la configuration du module.

## Activation du lien Domoticz

Dans le menu **Configuration**, sous la section **Paramètres Domoticz** :

1. Cochez **Envoyer à Domoticz ?**.
2. Configurez l’adresse IP, le port et les Idx de Domoticz.
3. Cliquez sur **Sauvegarder**.