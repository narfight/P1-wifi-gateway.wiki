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
> **Note** : Domoticz n'est pas la solution recommande. Le module n'est pas testé sur cette plateforme et aucun développement n'est prévu