## Aansluiten van de serial gateway op de Ducobox
De serial gateway sluit je met een kabel aan op de Ducobox. Je creëert daarmee een seriële verbinding tussen de gateway en de Ducobox. Hierdoor is informatie op te vragen zoals de huidige status, de ingestelde snelheid van de ventilator, de CO2 waarde van een CO2 sensor en de temperatuur van een CO2 sensor. Het is helaas niet mogelijk om via de seriële verbinding de ventilatiemodus aan te passen. Als je de ventilatiemodus wilt wijzigen dan heb je daarvoor de [RF Gateway](https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/wiki/Hardware---RF-Gateway) nodig.

**LET OP: Sluit pas de gateway aan op de Ducobox nadat je de plugins hebt geconfigureerd!<br />Anders zal de gateway de seriële input van de Ducobox als commando's verwerken.**


## Soorten plugins
De serial gateway kent vijf verschillende plugins. Afhankelijk van de apparaten die je uitleest moet je één of meerdere plugins activeren. Voor het uitlezen van alle waarden uit de Ducobox moet je bijvoorbeeld de Serial Gateway-plugin vier keer activeren.

<table cellspacing="0">
<tr>
<td rowspan="2"><sub><strong>Uit te lezen apparaat:</strong></sub></td>
<td colspan="2" align="center"><sub><strong>Ducobox</strong></sub></td>
<td colspan="2" align="center"><sub><strong>CO2 Boxsensor</strong></sub></td>
<td align="center"><sub><strong>Vocht Boxsensor</strong></sub></td>
<td align="center"><sub><strong>Bedieningsschakelaar <br/>
CO₂ Ruimtesensor</strong></sub></td>
<td align="center"><sub><strong>Bedieningsschakelaar<br/>
Vocht Ruimtesensor</strong></sub></td>
</tr>
<tr>
<td valign="middle" colspan="2" align="center"><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/ducobox_silent.png" width="100" /></td>
<td valign="middle" colspan="2" align="center"><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/boxsensor.jpg" width="100" /></td>
<td valign="middle" align="center"><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/boxsensor.jpg" width="100" /></td>
<td valign="middle" align="center"><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/bedieningsschakelaar.png" width="100" /></td>
<td valign="middle" align="center"><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/bedieningsschakelaar.png" width="100"/></td>
</tr>

<tr>
<td><sub><strong>Plugin naam</strong></sub></td>
<td><sub>Serial Gateway</sub></td>
<td nowrap><sub>FanSpeed</sub></td>
<td nowrap><sub>Box Sensor - <br />CO2</sub></td>
<td nowrap><sub>Box Sensor - Temperature <br />& humidity sensor</sub></td>
<td nowrap><sub>Box Sensor - Temperature <br />& humidity sensor</sub></td>
<td nowrap><sub>External CO2 Sensor (CO2 & Temperature)</sub></td>
<td nowrap><sub>External Humidity Sensor</sub></td>
</tr>

<tr>
<td valign="top"><sub><strong>Pluginnummer</strong></sub></td>
<td valign="top"><sub>P151</sub></td>
<td valign="top"><sub>P156</sub></td>
<td valign="top"><sub>P152</sub></td>
<td valign="top"><sub>P153</sub></td>
<td valign="top"><sub>P153</sub></td>
<td valign="top"><sub>P154</sub></td>
<td valign="top"><sub>P155</sub></td>
</tr>
	
<tr>
<td valign="top" nowrap><strong><sub>Uitgelezen waarden:</sub></strong></td>
<td valign="top" nowrap><sub><font size="1">- Ventilationmode <br />
- Ventilation Percentage<br />
- Current fan value<br />
- Countdown</font></sub></td>
<td valign="top" nowrap><sub>- Fanspeed (RPM)</sub></td>
<td valign="top" nowrap><sub>- CO2 PPM</sub></td>
<td valign="top" nowrap><sub>- Temperatuur</sub></td>
<td valign="top" nowrap><sub>- Temperatuur <br />
- Luchtvochtigheid</sub></td>
<td valign="top" nowrap><sub>- Temperatuur <br />
- CO2 PPM</sub></td>
<td valign="top" nowrap><sub>- Temperatuur <br />
- Luchtvochtigheid</sub></td>
</tr>




<tr>
<td><sub><strong>Opmerking:</strong></sub></td>
<td align="center" valign="top"><sub>Activeer deze plugin meerdere keren om de verschillende waarden uit te lezen. Minimaal één plugin moet de waarde 'Ventilationmode (main plugin)' uitlezen. Deze plugin vraagt alle waardes uit via de seriële verbinding.</sub></td>
<td align="center"><sub><strong></strong></sub></td>
<td align="center"><sub><strong></strong></sub></td>
<td align="center" valign="top"><sub>De CO2 boxsensor leest de CO2 PPM en de temperatuur uit. Geen luchtvochtigheid. De waarde voor de luchtvochtigheid blijft daarom op 0.</sub></td>

<td align="center" valign="top"><sub><strong></strong></sub></td>
<td align="center" valign="top"><sub>Activeer deze plugin twee keer om de waarden uit te lezen: eenmaal voor CO2 PPM en eenmaal voor temperatuur. </sub></td>
<td align="center" valign="top"><sub></sub></td>
</tr>

<tr>
<td><sub><strong>Configuratie:</strong></sub></td>
<td align="center" valign="top" colspan="2"><a href="https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/wiki/Configureren---Serial-gateway---Ducobox" rel="nofollow"><sub>Klik hier voor de configuratiehandleiding</sub</a></td>"

<td align="center" valign="top" colspan="2"><a href="https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/wiki/Configureren---Serial-gateway---CO2-Boxsensor" rel="nofollow"><sub>Klik hier voor de configuratiehandleiding</sub</a></td>"


<td align="center" valign="top"><a href="https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/wiki/Configureren---Serial-gateway---Vocht-Boxsensor" rel="nofollow"><sub>Klik hier voor de configuratiehandleiding</sub</a></td>
<td align="center" valign="top"><a href="https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/wiki/Configureren---CO2-Ruimtesensor" rel="nofollow"><sub>Klik hier voor de configuratiehandleiding</sub</a></td>
<td align="center" valign="top"><a href="https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/wiki/Configureren---Vocht-Ruimtesensor" rel="nofollow"><sub>Klik hier voor de configuratiehandleiding</sub</a></td>

</tr>


</table>


**Plugin 1: DUCO Serial Gateway (P151)**: <br/>Deze plugin leest data over de ducobox zelf uit. Je kan hiermee de flow oftewel de snelheid van de ventilator (0 - 100%) uitlezen en de ventilatiestand (auto,laag,midden,hoog). De volgende ducoboxen worden ondersteunt:
* [DucoBox Silent](https://www.duco.eu/nl-nl-producten/nl-nl-luchtafvoer/nl-nl-ventilatieboxen-en-ventilatiewarmtepompen/nl-nl-ducoboxsilent)



**Plugin 2: Box Sensor - CO2 (P152) en <br /> Plugin 3: Box Sensor - Box Sensor - Temperature & humidity sensor (P153):** <br/>Duco heeft een aantal boxsensoren die met een kabel aangesloten worden op de Ducobox. Deze boxsensoren kunnen elk afzonderlijk in een specifieke kanaalopening van de afvoerbox geklikt worden. Er is een CO2 boxsensor en een vocht boxsensor. Door deze plugin meerdere keren te activeren kun je meerdere boxsensoren uitlezen. De volgende boxsensors worden ondersteunt:

* [CO2 Boxsensor](https://www.duco.eu/nl-nl-producten/nl-nl-luchtafvoer/nl-nl-sturingscomponenten/nl-nl-boxsensor/nl-nl-co2-boxsensor)
* [Vocht Boxsensor](https://www.duco.eu/nl-nl-producten/nl-nl-luchtafvoer/nl-nl-sturingscomponenten/nl-nl-boxsensor/nl-nl-vocht-boxsensor)

- Uitlezen van een CO2 boxsensor: activeer P152 om de CO2 uit te lezen en activeer P153 om de temperatuur uit te lezen.
- Uitlezen van een luchtvochtigheidsboxsensor: activeer P153 om de temperatuur en luchtvochtigheid uit te lezen.

**Plugin 4: DUCO Serial GW - External CO2 Sensor (P154):**<br/>Er zijn diverse bedieningsschakelaars die je aan de Ducobox kan koppelen. Sommige bedieningsschakelaars hebben ook een sensor aan boord. Dit zijn de 'CO₂ Ruimtesensor - Bedieningsschakelaar' en de 'Vocht Ruimtesensor - Bedieningsschakelaar'. Alle bedieningsschakelaars vind je hier. Met deze plugin kun je de CO2 en temperatuur uitlezen van een externe CO2 schakelaar. Door deze plugin meerdere keren te activeren kun je meerdere Bedieningsschakelaars uitlezen.

De volgende bedieningsschakelaars worden ondersteunt:
* [Vocht Ruimtesensor - Bedieningsschakelaar](https://www.duco.eu/nl-nl-producten/nl-nl-luchtafvoer/nl-nl-sturingscomponenten/nl-nl-bedieningsschakelaar/nl-nl-bedieningmetgentegreerdevochtsensor)

**Plugin 5: DUCO Serial GW - External Humidity Sensor (P155):**<br/>Met deze plugin kun je het vochtheidsgehalte en temperatuur uitlezen van een vochtruimtesensor bedieningsschakelaar. Door deze plugin meerdere keren te activeren kun je meerdere Bedieningsschakelaars uitlezen.

De volgende bedieningsschakelaars worden ondersteunt:
* [Vocht Ruimtesensor - Bedieningsschakelaar](https://www.duco.eu/nl-nl-producten/nl-nl-luchtafvoer/nl-nl-sturingscomponenten/nl-nl-bedieningsschakelaar/nl-nl-bedieningmetgentegreerdevochtsensor)



## Configureren van de plugins

### Configureren van Serial gateway plugin (P151)

### Seriële poort inschakelen
**LET OP: sinds 01-01-2020 dien je het vinkje wel in te schakelen! Sluit pas de gateway aan op de Ducobox nadat je de plugins hebt geconfigureerd!**
Standaard reageert ESPeasy op commando’s die over de seriele poort worden verstuurd. Om te voorkomen dat ESPeasy gaat reageren op de informatie die de Ducobox verstuurt moeten we die functie uitschakelen.   
* Ga naar het tabblad '**Tools**' en klik op '**Advanced**'. 
* Vul de volgende velden in:
  * **Serial Log Level**: selecteer "**none**" zodat je geen debug informatie via de seriële poort wordt gestuurd
  * **Web Log Level**: selecteer "**debug**" om logging via de webinterface van espeasy te zien
  * **Enable Serial port**: zet dit vinkje uit

<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/tools_advanced_serial_settings.jpg" height="300"></td></tr></table>


### Plugin activeren
Om de plugin te activeren volg je de volgende stappen:

* Ga naar het tabblad ‘**devices**’
* Klik op ‘**Edit**’ bij een van de taken die leeg zijn
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/add_task.jpg" height="300"></td></tr></table>

* Selecteer in de dropdown lijst ‘**DUCO Serial Gateway**’
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/add_task_select_plugin.jpg" height="200"></td></tr></table>


### Plugin configureren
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


<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/serial_gw_configuration.jpg" height="300"></td></tr></table>

Klik op ‘**Submit**’ om de gegevens op te slaan.
Op het tabblad 'devices' zie je nu de plugin staan:

<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/serial_gw_configuration_finished.jpg" height="300"></td></tr></table>

Binnen ongeveer 60 seconden zal de plugin de informatie opvragen bij de Ducobox. Wanneer je de 'devices' pagina opnieuw opent zie je de uitgelezen waarden in de groene vakken. 
* 'FLOW_PERCENTAGE' is de ventilatorsnelheid in percentage. 
* 'DUCO_STATUS' is de huidige ventilatiestand (0=auto,1=low,2=middle,3=high).

<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/serial_gw_configuration_finished2.jpg" height="300"></td></tr></table>


### 2.3.2 Configureren van Box sensors Plugin


### 2.3.3 Configureren van Externe schakelaars/sensoren plugin
Vul op de 'task settings' pagina de volgende twee velden in: Ducobox nodenumber en CO2 controller nodenumber. Het nummer van de ducobox is altijd 1. Het nummer van de CO2 is afhankelijk van de configuratie 2, 3, 4 of hoger.

