De data uitwisseling tussen de gateway en Home Assistant verloopt via het MQTT-protocol (Message Queue Telemetry Transport).

Deze handleiding bestaat uit de volgende stappen:
1. Op Home Assistant - installeer en configureer de standaard MQTT broker via de add-on store
2. Controleer dat je MQTT berichten kan ontvangen en verzenden via client op je client OS
3. Configureren van de Ventilation Gateway
4. Configureren van Home Assistant



## 1. Op Home Assistant - installeer en configureer de standaard MQTT broker via de add-on store



## 2. Controleer dat je MQTT berichten kan ontvangen en verzenden via client op je client OS



## 3. Configureren van de Ventilation Gateway



## 4. Configureren van Home Assistant





**Versturen van een commando vanuit HASS over MQTT naar de gateway:**

* mosquitto_pub -t /ESP1/cmd -m 'VENTMODE,HIGH,0'
* mosquitto_pub -t /ESP1/cmd -m 'VENTMODE,MIDDLE,0'
* mosquitto_pub -t /ESP1/cmd -m 'VENTMODE,LOW,0'
* mosquitto_pub -t /ESP1/cmd -m 'VENTMODE,AUTO,0'


Met dank aan arcangel321, Jandokus en Alex van der Baan.