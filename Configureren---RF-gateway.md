
## Extra stappen bij een zelf gecompileerde versie 
Wanneer je geen gebruik maakt van de .bin firmware maar de broncode zelf gaat compileren dan moet je een aantal extra stappen nemen voordat je de plugins kan instellen. Zie ["Hardware RF Gateway extra stappen zelf gecompileerde firmware"](https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/wiki/Hardware---RF-Gateway---extra-stappen-zelf-gecompileerde-firmware).

## Plugin activeren
Om de plugin te activeren volg je de volgende stappen:

* Ga naar het tabblad ‘**devices**’
* Klik op ‘**Edit**’ bij een van de taken die leeg zijn
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/add_task.jpg" height="300"></td></tr></table>

* Selecteer in de dropdown lijst ‘**DUCO Ventilation remote**’
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/add_task_select_plugin.jpg" height="200"></td></tr></table>


## Plugin configureren
Je komt nu automatisch op de configuratiepagina van de RF plugin.
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/Configureren RF gateway - devicepage.png" height="500"></td></tr></table>

* Om de plugin te configureren vul je de volgende velden in:
**Task Settings	**
   * **Name**: geef de taak een naam (geen spaties en speciale tekens)
   * **Enabled**: vink dit vak aan
**Sensor**
   * **GPIO ← Interrupt pin (CC1101)**: pin waarop de interrupt van de CC1101 binnenkomt (standaard GPIO-5 (D1) )
   * **GPIO → Status LED**: pin waarop de interrupt van de CC1101 binnenkomt (Blauwe led = GPIO-5 (D2), Groene led = GPIO-0 (D3) )

**Remote RF Controls**
   * **Network ID (HEX)**: NIET INVULLEN. Dit is het netwerkadres van je Ducobox. Nadat de gateway succesvol is gekoppeld zal het netwerkadres automatisch ingevuld worden.
   * **Device Address**: NIET INVULLEN. Dit is het adres van de gateway in het Ducobox netwerk. Nadat de gateway succesvol is gekoppeld zal de Ducobox automatisch een adres toewijzen aan de gateway.
   * **Log serial messages to syslog**: optioneel - als je dit aanvinkt kun je de RF berichten van je Ducobox terugzien in de logs (voor stabiliteit uitschakelen).

**Data Acquisition**
   * **Send to Controller**: aanvinken als je de status wilt doorsturen naar Domoticz of een ander systeem.
   * **Interval**: Het aantal seconden tussen het versturen van de status naar Domoticz of een ander systeem.

Klik op "Submit" om de instellingen op te slaan.


## Koppelen van de gateway aan de Ducobox

### Activeren "Installer mode" op de Ducobox
Om de unit toe te voegen aan de ducobox dient op de ducobox de 'installer mode' geactiveerd te worden. Dit kan op twee manieren: via de Ducobox of via een gekoppelde afstandsbediening.

<table>
<tr><td valign="top">
<strong>"Installer mode" activeren via de Ducobox</strong> <br />
'Installer mode' kan geactiveerd worden door de ‘INST’ knop van de DucoBox Silent in te drukken. moet je de witte deksel  Wanneer de LED op de master unit begint groen te knipperen, is ‘Installer mode’ actief. 


</td> <td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/ducobox-installerknop.png" width="800">
</td></tr>
<tr><td valign="top">
<strong>"Installer mode" activeren via een bedieningsschakelaar</strong> <br />
Activeer ‘Installer mode’ door lang gelijktijdig op 2 diagonale knoppen van een aangemelde bediening te drukken. De LED zal snel groen knipperen.

</td><td > 
<img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/ducobox-installerknop-component.png" width="600">

</td></tr>
</table>




Dit kan ook via een bestaande component. Zie daarvoor de handleiding.

Hierna kan het join commando gegeven worden aan de unit. De unit ontvangt automatisch het juiste netwerk ID en node nummer. Controleer de weblog voor eventuele fouten.
