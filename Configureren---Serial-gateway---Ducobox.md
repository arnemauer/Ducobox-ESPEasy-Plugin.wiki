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

<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/sergw_serial_and_log_setting.png" width="550"></td></tr></table>


## Plugin activeren
Om de plugin te activeren volg je de volgende stappen:

* Ga naar het tabblad ‘**devices**’
* Klik op ‘**Add**’ bij een van de taken die leeg zijn
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/add_task.jpg" width="550"></td></tr></table>

* Selecteer in de dropdown lijst ‘**DUCO Serial Gateway**’
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/add_task_select_plugin.jpg" width="550"></td></tr></table>


## Plugin configureren
* Om de plugin te configureren vul je de volgende velden in:
   * **Name**: geef de taak een naam (geen spaties en speciale tekens)
   * **Enabled**: vink dit vak aan

* **Sensor**
   * **GPIO → Status LED**: optioneel: pin waarop je seriële activiteit d.m.v. een led ziet (Blauwe led = GPIO-5 (D2), Groene led = GPIO-0 (D3) )

   * **Output Value Type:**: Selecteer hier de waarde die je uit wilt lezen. Er moet altijd één plugin zijn waarbij "**Ventilationmode (main plugin)**" is geselecteerd.
   * **Log serial messages to syslog**: optioneel - als je dit aanvinkt kun je de seriële berichten van je Ducobox terugzien in de logs
   * **Disable gateway serial to use gateway as usb-cable for network tool:** wanneer dit vakje is aangevinkt zal de gateway alle seriële plugins tijdelijk uitschakelen en zich gedragen als een "Duco Network Tool-kabel". Nadat je het vinkje aan hebt gezet plug je de gateway in een laptop/pc en start je het programma "Duco Network Tool". [Klik hier voor meer informatie.](https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/wiki/DUCO-Network-tool)

<br />
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/sergw_configureren_main.png" width="550"></td></tr></table>
 <br />

* Klik op ‘**Submit**’ om de gegevens op te slaan.
<br />

Binnen ongeveer 60 seconden zal de plugin de informatie opvragen bij de Ducobox. <br />
Wanneer je de 'devices' pagina opnieuw opent zie je de ventilatiestand onder het tabblad "**devices**". <br />
'Ventilationmode' is de huidige ventilatiestand (0=auto,1=low,2=middle,3=high).


<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/sergw_configureren_eerste_taak.png" width="550"></td></tr></table>

## Meerdere waardes uitlezen
De serial plugin kan vier waarden uitlezen:
* Ventilationmode
* Ventilation Percentage
* Current fan value
* Countdown

Er moet altijd één plugin zijn waarbij "**Ventilationmode (main plugin)**" is geselecteerd. Die plugin zal de waarden uitlezen van de Ducobox. Om de andere waardes uit te lezen voeg je de plugin meerdere keren zoals bij de stap "Plugin activeren" in deze handleiding. 

<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/sergw_configureren_vier_plugins.png" width="550"></td></tr></table>

# Configureren van FanSpeed plugin (P156)
## Plugin activeren
Om de plugin te activeren volg je de volgende stappen:

* Ga naar het tabblad ‘**devices**’
* Klik op ‘**Add**’ bij een van de taken die leeg zijn
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/add_task.jpg" width="550"></td></tr></table>

* Selecteer in de dropdown lijst ‘**DUCO Serial GW - FanSpeed**’
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/add_task_select_plugin.jpg" width="550"></td></tr></table>


## Plugin configureren
* Om de plugin te configureren vul je de volgende velden in:
   * **Name**: geef de taak een naam (geen spaties en speciale tekens)
   * **Enabled**: vink dit vak aan
   * **Log serial messages to syslog**: optioneel - als je dit aanvinkt kun je de seriële berichten van je Ducobox terugzien in de logs

<br />
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/SERGW_fanspeed_task_settings.png" width="550"></td></tr></table>
 <br />

* Klik op ‘**Submit**’ om de gegevens op te slaan.
<br />

Binnen ongeveer 60 seconden zal de plugin de informatie opvragen bij de Ducobox. <br />
Wanneer je de 'devices' pagina opnieuw opent zie je de ventilatiestand onder het tabblad "**devices**". <br />
'Ventilationmode' is de huidige ventilatiestand (0=auto,1=low,2=middle,3=high).


<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/SERGW_fanspeed_devicepage.png" width="550"></td></tr></table>

