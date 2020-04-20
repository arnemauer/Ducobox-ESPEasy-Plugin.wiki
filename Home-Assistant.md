Info volgt

**Versturen van een commando vanuit HASS over MQTT naar de gateway:**

* mosquitto_pub -t /ESP1/cmd -m 'VENTMODE,HIGH,0'
* mosquitto_pub -t /ESP1/cmd -m 'VENTMODE,MIDDLE,0'
* mosquitto_pub -t /ESP1/cmd -m 'VENTMODE,LOW,0'
* mosquitto_pub -t /ESP1/cmd -m 'VENTMODE,AUTO,0'