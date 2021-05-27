De data uitwisseling tussen de gateway en Home Assistant verloopt via het MQTT-protocol (Message Queue Telemetry Transport).

Deze handleiding bestaat uit de volgende stappen:
1. Installeer en configureer de standaard MQTT broker via de add-on store
2. Controleer dat je MQTT berichten kan ontvangen en verzenden via client op je client OS
3. Configureren van de Ventilation Gateway
4. Configureren van Home Assistant



## 1. Installeer en configureer de standaard MQTT broker via de add-on store 
Om MQTT berichten te kunnen ontvangen en versturen in Home Assistant moet je een MQTT broker installeren. 

**Maak eerst een mosquito gebruiker aan:**
1. Klik binnen Home Assistant op **Instellingen **-> **Gebruikers **->** Add User**. 
2. De naam en gebruikersnaam mogen hetzelfde zijn. 
3. Vul het wachtwoord in en bevestig het wachtwoord. 
4. De gebruiker hoeft geen beheerder te zijn.
5. Klik op 'create'.

**Volg de volgende stappen om de add-on te installeren:**
1. Navigeer in je Home Assistant naar _Supervisor -> Add-on Store_.
2. Zoek op 'Mosquitto broker' en klik erop.
3. Klik op de 'install' knop en wacht totdat de installeer voltooid is.

**Configureren van de MQTT broker:**
1. Klik op het tabblad **'configuration'**.
2. Vul de gebruikersnaam en wachtwoord in van de Mosquitto gebruiker die je eerder hebt gemaakt.
3. Klik op 'save'

**Starten van de MQTT broker:**
1. Klik op het tabblad **'info'**.
2. Klik op **'start'**.

## 2. Controleer dat je MQTT berichten kan ontvangen en verzenden via client op je client OS
1. Test met een MQTT client of je Home Assistant de MQTT-berichten juist ontvangen. 
Enkele clients zijn:
* MQTTLens (chrome extension): https://chrome.google.com/webstore/detail/mqttlens/hemojaaeigabkbcookmlgmdigohjobjm?hl=nl
* MQTT Test (Android app): https://play.google.com/store/apps/details?id=org.thinhlt.mqtttesttool&hl=en_GB

2. Controleer in het tabblad 'Logging' of de berichten binnenkomen bij in Home Assistant.

## 3. Configureren van de Ventilation Gateway
**Configureren van de gateway**
* Open de webpagina van de gateway in je browser
* Ga naar het tabblad **'Controllers'** 

    <img src="https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/raw/master/Screenshots/manual/gateway_controller_add.png" width="600">


* Klik op **'Add'**

    <img src="https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/raw/master/Screenshots/manual/gateway_controller_add_domoticz_http.png" width="600">

* Selecteer **"Home Assistant (openHAB) MQTT"** en klik op **'Submit'**

* Vul de volgende velden in: \
**Protocol**: Home Assistant (openHAB) MQTT \
**Controller IP**:	192.168.xxx.xxx (IP-adres van Home Assistant) \
**Controller Port**: 1883 (mqtt-poort van Domoticz) \
**Use Extended Credentials**: - aanvinken -  \
**Controller User**: - vul hier de gebruikersnaam van je Mosquitto gebruiker in- 	\
**Controller Password**: - vul hier het wachtwoord van je Mosquitto gebruiker in - 	\
**Enabled**: aanvinken

<table><tr><td><img src="https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/wiki/images/HomeAssistant/gateway_configure_mqtt_controller.png" width="500"></td></tr></table>

* Klik op **'Submit'**

**Controleren MQTT-berichten**
* Controleer in de ventilation gateway de systeemnaam via **Tools**-> **Advanced**-> **Check variables**
* Controleer nu in je MQTT client op je werkplek of je MQTT berichten kan ontvangen op %sysname%/# (in dit voorbeeld /VentilationGateway/#)


## 4. Configureren van Home Assistant



**VANAF HIER WORK IN PROGRESS!**
Configureer de sensor data in configurations.yaml
 
sensor duco:

  - platform: mqtt

    state_topic: "VentilationGateway/Ventilatie_gateway_RF/Ventilationmode"

    name: "DUCO info"

  - platform: mqtt

    state_topic: "VentilationGateway/DucoRoomTemp/Temperature"

    name: "DUCO temperature"

    unit_of_measurement: 'ºC'

  - platform: mqtt

    state_topic: "VentilationGateway/DucoBoxsensor/Temperature"

    name: "DUCO Box temperature"

    unit_of_measurement: 'ºC'

  - platform: mqtt

    state_topic: "VentilationGateway/DucoCo2Sensor/CO2_PPM"

    name: "DUCO CO2"

    unit_of_measurement: 'ppm'

  - platform: mqtt

    state_topic: "VentilationGateway/DucoBoxsensor/Relative_humidity"

    name: "DUCO Humidity"

    unit_of_measurement: '%'

  - platform: mqtt

    state_topic: "VentilationGateway/DucoFanspeed/FanSpeed"

    name: "DUCO actual fan speed"

    unit_of_measurement: 'rpm'

 

Configureer de switches in configurations.yaml
 

fan mqtt:

  - platform: mqtt

    name: "Ducobox Laag"

    command_topic: "VentilationGateway/cmd"

    state_topic: "VentilationGateway/Ventilatie_gateway_RF/Ventilationmode"

    payload_on: "VENTMODE,LOW,0"

    payload_off: "VENTMODE,AUTO,0"

    qos: 0

  - platform: mqtt

    name: "Ducobox Middel"

    command_topic: "VentilationGateway/cmd"

    state_topic: "VentilationGateway/Ventilatie_gateway_RF/Ventilationmode"

    payload_on: "VENTMODE,MIDDLE,0"

    payload_off: "VENTMODE,AUTO,0"

    qos: 0

  - platform: mqtt

    name: "Ducobox Hoog"

    command_topic: "VentilationGateway/cmd"

    state_topic: "VentilationGateway/Ventilatie_gateway_RF/Ventilationmode"

    payload_on: "VENTMODE,HIGH,0"

    payload_off: "VENTMODE,AUTO,0"

    qos: 0

  - platform: mqtt

    name: "Ducobox AUTO"

    command_topic: "VentilationGateway/cmd"

    state_topic: "VentilationGateway/Ventilatie_gateway_RF/Ventilationmode"

    payload_on: "VENTMODE,AUTO,0"

    payload_off: "VENTMODE,AUTO,0"

    qos: 0

 

Configureer de cards in Lovelace
 

  - badges: []

    cards:

      - entities:

          - entity: sensor.duco_info

          - entity: sensor.duco_actual_fan_speed

          - entity: sensor.duco_temperature

          - entity: sensor.duco_co2

          - entity: sensor.duco_humidity

          - entity: sensor.duco_box_temperature

        title: Duco Box Silent

        type: entities

      - entities:

          - entity: fan.ducobox_auto

          - entity: fan.ducobox_laag

          - entity: fan.ducobox_middel

          - entity: fan.ducobox_hoog

        show_header_toggle: false

        title: Duco Schakelaars

        type: entities

    icon: 'mdi:fan'

    path: duco

    title: Duco

 

Nu ben je klaar, er zijn mooiere cards en switches opties maar dit is ene eerste werkende setup.



















**Versturen van een commando vanuit HASS over MQTT naar de gateway:**

* mosquitto_pub -t /ESP1/cmd -m 'VENTMODE,HIGH,0'
* mosquitto_pub -t /ESP1/cmd -m 'VENTMODE,MIDDLE,0'
* mosquitto_pub -t /ESP1/cmd -m 'VENTMODE,LOW,0'
* mosquitto_pub -t /ESP1/cmd -m 'VENTMODE,AUTO,0'


Met dank aan arcangel321, Jandokus en Alex van der Baan.