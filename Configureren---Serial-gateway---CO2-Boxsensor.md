De CO2 boxsensor leest de CO2 PPM en de temperatuur uit. Om de CO2 PPM uit te lezen activeer je "Box Sensor -
CO2"-plugin. Voor het uitlezen van de temperatuur activeer je de "Box Sensor - Temperature & humidity sensor"-plugin. Aangezien de CO2 boxsensor geen luchtvochtigheid uitleest zal die waarde op 0 blijven staan.

# Configureren van Box Sensor - CO2 plugin (P152)

## Plugin activeren
Om de plugin te activeren volg je de volgende stappen:

* Ga naar het tabblad ‘**devices**’
* Klik op ‘**Add**’ bij een van de taken die leeg zijn
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/add_task.jpg" width="550"></td></tr></table>

* Selecteer in de dropdown lijst ‘**DUCO Serial GW - Box Sensor - CO2**’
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

# Configureren van Box Sensor - Temperature & humidity sensor (P153)

## Plugin activeren
Om de plugin te activeren volg je de volgende stappen:

* Ga naar het tabblad ‘**devices**’
* Klik op ‘**Add**’ bij een van de taken die leeg zijn
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/add_task.jpg" width="550"></td></tr></table>

* Selecteer in de dropdown lijst ‘**	DUCO Serial GW - Box Sensor - CO2 (temp) & humidity sensor (temp & hum)**’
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







