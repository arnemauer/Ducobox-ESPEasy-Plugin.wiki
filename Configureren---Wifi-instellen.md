## Aansluiten van de gateway
De ESP8266-chip gebruikt veel stroom tijdens het opstarten en het versturen van data naar je wifi netwerk. Voor de stabiliteit van de gateway is het daarom belangrijk om een zo kort mogelijke en kwalitatief goede kabel te gebruiken. Je kan daarbij denken aan Anker kabels en de originele oplaadkabels van je smartphone. Daarnaast is een goede usb adapter met voldoende vermogen noodzakelijk. 

Dit zijn adapters die minimaal 2 ampere kunnen leveren. Een aantal goede adapters zijn:
* [Ikea](https://www.ikea.com/nl/nl/p/koppla-usb-lader-met-3-poorten-wit-20415027/)
* [Anker](https://www.anker.com/uk)
* Samsung 

## Verbinden met je wifi netwerk
De eerste keer dat je de gateway opstart functioneert hij als een draadloos toegangspunt met de naam “VENTILATION_GATEWAY_0”. Maak met je computer of smartphone verbinding met het toegangspunt en voer als wachtwoord “configesp” in. 

Open daarna je webbrowser. Je komt automatisch terecht op de configuratiepagina. 
Kom je niet op de configuratiepagina? Dan kun je de volgende url intypen: http://192.168.4.1

<table><tr><td>
<img src="https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/raw/master/Screenshots/manual/esp_wifi_config.jpg" width="500" style="border: 1px solid #ccccc5"/>
</td></tr></table>

Kies op de configuratiepagina de naam van het wifi-netwerk waarmee je de gateway mee wilt laten verbinden en voer het bijbehorende wachtwoord in. Druk op Connect om de verbinding op te zetten. De gateway start opnieuw op en verbind daarna met je netwerk.

<table><tr><td>
<img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/wifi_setup_connecting.jpg" width="300" style="border: 1px solid #ccccc5"/>
</td></tr></table>


Als alles gelukt is, komt je op de hoofdpagina van de gateway terecht. Je ziet met welke wifi toegangspunt de gateway is verbonden en het ip-adres van de gateway.

<table><tr><td>
<img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/wifi_setup_connected.jpg" width="500" style="border: 1px solid #ccccc5"/>
</td></tr></table>

Schakel op je apparaat over op je thuisnetwerk en klik op de blauwe knop met het ip-adres van je gateway.