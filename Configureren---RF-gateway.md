
## Extra stappen bij een zelf gecompileerde versie 
Wanneer je geen gebruik maakt van de .bin firmware maar de broncode zelf gaat compileren dan moet je een aantal extra stappen nemen voordat je de plugins kan instellen. Zie ["Hardware RF Gateway extra stappen zelf gecompileerde firmware"](https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/wiki/Hardware---RF-Gateway---extra-stappen-zelf-gecompileerde-firmware).

## Plugin activeren
Om de plugin te activeren volg je de volgende stappen:

* Ga naar het tabblad ‘**devices**’
* Klik op ‘**Edit**’ bij een van de taken die leeg zijn
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/add_task.jpg" height="300"></td></tr></table>

* Selecteer in de dropdown lijst ‘**DUCO Ventilation remote**’
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/add_task_select_plugin.jpg" height="200"></td></tr></table>


### Plugin configureren
* Om de plugin te configureren vul je de volgende velden in:
   * **Name**: geef de taak een naam (geen spaties en speciale tekens)
   * **Enabled**: vink dit vak aan
   * **GPIO ← Interrupt pin (CC1101)**: pin waarop de interrupt van de CC1101 binnenkomt (standaard GPIO-5 (D1) )
   * **GPIO → Status LED**: pin waarop de interrupt van de CC1101 binnenkomt (Blauwe led = GPIO-5 (D2), Groene led = GPIO-0 (D3) )
   * **Log serial messages to syslog**: optioneel - als je dit aanvinkt kun je de seriële berichten van je Ducobox terugzien in de logs
   * **Send to Controller**: niet aanvinken! De plugin zorgt er zelf voor dat de waardes naar Domoticz worden gestuurd.
   * **Interval**: Het aantal seconden tussen het opvragen van de status aan de Ducobox.
