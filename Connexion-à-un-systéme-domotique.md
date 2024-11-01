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
## Dans Domoticz
1. Ouvrez Domoticz et aller dans **Configuration** --> **Hardware**
2. **Si vous n'avez pas déjà un Dummy device** : Ajoutez un **Dummy (Does nothing, use for virtual swithes only)**:
![image](https://github.com/user-attachments/assets/857daaf1-0688-4afd-b5fd-6316f89a6192)
3. Cliquer sur **Create Virtual Sensors** :
![image](https://github.com/user-attachments/assets/60491cf6-15ad-4b63-95dd-fa4410874739)
4. Ajouter une capteur de type "Counter Incremental" pour le Gas :
![image](https://github.com/user-attachments/assets/29957952-0610-4d85-b6d6-04ff27851177)
5. Ajouter un capteur de type **Electric (Instant+Counter)** pour l'électricité :
![image](https://github.com/user-attachments/assets/4ad2a9a6-e013-42e1-8108-43ab513a4e31)




> **Note** : Domoticz n'est pas la solution recommande. Le module n'est pas testé sur cette plateforme et aucun développement n'est prévu
## Activation du lien Domoticz

Dans le menu **Configuration**, dans la section **Paramètres Domoticz
**, cochez **Envoyer à Domoticz ?** et cliquez sur **Sauvegarder**.