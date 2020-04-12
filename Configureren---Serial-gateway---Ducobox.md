# Configureren van Serial gateway plugin (P151)

## Seriële poort en logging inschakelen
**Seriële poort inschakelen:** Voor het communiceren met de Ducobox maakt de gateway gebruik van de seriële verbinding. Bij oudere firmwares (voor 01-01-2020) moest dit vinkje uitgeschakeld zijn, bij nieuwe firmwares moet dit vinkje aangevinkt zijn (staat standaard aan).
<br />

**Seriële logging uitschakelen:** Om te voorkomen dat gateway logging informatie over de seriële verbinding naar de Ducobox gaat versturen moet seriële logging uitgeschakeld worden. 
  
* Ga naar het tabblad '**Tools**' en klik op '**Advanced**'. 
* Vul de volgende velden in:
  * **Serial Log Level**: selecteer "**none**" zodat je geen debug informatie via de seriële poort wordt gestuurd
  * **Web Log Level**: selecteer "**debug**" om logging via de webinterface van espeasy te zien
  * **Enable Serial port**: zet dit vinkje **AAN**

<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/tools_advanced_serial_settings.jpg" height="300"></td></tr></table>


## Plugin activeren
Om de plugin te activeren volg je de volgende stappen:

* Ga naar het tabblad ‘**devices**’
* Klik op ‘**Edit**’ bij een van de taken die leeg zijn
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/add_task.jpg" height="300"></td></tr></table>

* Selecteer in de dropdown lijst ‘**DUCO Serial Gateway**’
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/add_task_select_plugin.jpg" height="200"></td></tr></table>


## Plugin configureren
* Om de plugin te configureren vul je de volgende velden in:
   * **Name**: geef de taak een naam (geen spaties en speciale tekens)
   * **Enabled**: vink dit vak aan
   * **Ducobox nodenumber**: het adres van je Ducobox (standaard 1)
   * **Log serial messages to syslog**: optioneel - als je dit aanvinkt kun je de seriële berichten van je Ducobox terugzien in de logs
   * **Send to Controller**: niet aanvinken! De plugin zorgt er zelf voor dat de waardes naar Domoticz worden gestuurd.
   * **Interval**: Het aantal seconden tussen het opvragen van de status aan de Ducobox.

* Indien je domoticz gebruikt:
   * **IDX Flow percentage**: vul bij ‘het IDX in van het apparaat wat je in Domoticz hebt aangemaakt
   * **IDX Ducobox status**: vul bij het IDX in van het apparaat wat je in Domoticz hebt aangemaakt


<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/sergw_configureren_main.png" height="300"></td></tr></table>

Klik op ‘**Submit**’ om de gegevens op te slaan.
Op het tabblad 'devices' zie je nu de plugin staan:

<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/serial_gw_configuration_finished.jpg" height="300"></td></tr></table>

Binnen ongeveer 60 seconden zal de plugin de informatie opvragen bij de Ducobox. Wanneer je de 'devices' pagina opnieuw opent zie je de uitgelezen waarden in de groene vakken. 
* 'FLOW_PERCENTAGE' is de ventilatorsnelheid in percentage. 
* 'DUCO_STATUS' is de huidige ventilatiestand (0=auto,1=low,2=middle,3=high).

<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/serial_gw_configuration_finished2.jpg" height="300"></td></tr></table>

