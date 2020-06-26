# OTA-update (Over The Air)
De firmware kan worden geüpgraded met OTA (Over The Air). Dus in plaats van met een kabel verbinding met de gateway te gebruiken, kan de firmware via de wifi verbinding geüpgraded worden. Je hebt daarvoor het .bin bestand nodig. Dat bestand kun je downloaden uit de Github Repository.

**LET OP:** bekijk eerst [wat er gewijzigd is in de code](https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/commits/master) voordat je de firmware gaat updaten. Zo weet je wat je kan verwachten van de nieuwe firmware. 

Het kan zijn dat de gateway niet reageert zoals je verwacht. Het is dan handig om de gateway via de kabel te flashen (zie hieronder). Eerst met blank_4mb.bin om alle data te wissen en daarna met de nieuwe firmware die je wilt flashen.

* Open de webpagina van de gateway.
* Ga naar het tabblad '**Tools**' en klik op '**Update Firmware**'. 
<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/firmware_update_toolspage.png" width="550"></td></tr></table>

* Onder '**Firmware**' klik je op '**Bestand kiezen**'.
* Selecteer het .bin bestand met daarin de firmware die je wilt flashen naar de gateway.

<table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/firmware_update_upload.png" width="550"></td></tr></table>

* Klik op '**Update Firmware**'
* Wacht totdat de update is voltooid. 
* Herstart de gateway door de stroom er 10 seconden af te halen.
* De update is voltooid.

# update via de usbpoort
volgt...
