Na het installeren van de Ventilation Gateway zou het mogelijk moeten zijn om de ventilatie te bedienen via een internet browser.
Zoek het IP adres ip van de Ventilation Gateway (Vervang 192.168.1.73 in onderstaande voorbeelden door het ip adres van je gateway)
Zorg er via de settings van je wifi router voor dat dit een vast ip adres is.

Open een internetbrowser en probeer deze link (met eigen ip adres)
http://192.168.1.73/control?cmd=VENTMODE,HIGH

Als het goed is gaat de ventilatie op de hoogste stand en zie je dit:
<table><tr><td><img src="https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/wiki/images/Homey/check_http_command.png" width="500"></td></tr></table>

Zet hem terug op auto met:
http://192.168.1.73/control?cmd=VENTMODE,AUTO

Als bovenstaande werkt kan je de flows maken in Homey.
Maak een nieuwe flow. Bij Als kies je Flow -> Deze flow is gestart
Bij dan kies je logica -> Maak een http … request naar <tekst> met header <tekst> en body <tekst>
<table><tr><td><img src="https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/wiki/images/Homey/flow1.png" width="500"></td></tr></table>


Bij de puntjes kies je **"GET"**
<table><tr><td><img src="https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/wiki/images/Homey/flow2.png" width="500"></td></tr></table>

Klik daarna op de **"text"** na naar
<table><tr><td><img src="https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/wiki/images/Homey/flow3.png" width="500"></td></tr></table>

Vul hier een van deze links in (wel IP adres vervangen)
* http://192.168.1.73/control?cmd=VENTMODE,AUTO
* http://192.168.1.73/control?cmd=VENTMODE,LOW
* http://192.168.1.73/control?cmd=VENTMODE,MIDDLE
* http://192.168.1.73/control?cmd=VENTMODE,HIGH
* http://192.168.1.73/control?cmd=VENTMODE,NOTHOME

De andere velden kunnen leeg blijven
<table><tr><td><img src="https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/wiki/images/Homey/flow4.png" width="500"></td></tr></table>

Sla de flow op en herhaal bovenstaande voor de andere links (AUTO,LOW,MIDDLE en NOTHOME)



**Mijn flows:**
**https://homey.app/nl-nl/flow/4RyyzC/**
**https://homey.app/nl-nl/flow/KUGyzC/**
**https://homey.app/nl-nl/flow/8zKyzC/**
**https://homey.app/nl-nl/flow/WZNyzC/**
**https://homey.app/nl-nl/flow/UHQyzC/**


**Met dank aan Harry Gobits voor deze handleiding.**