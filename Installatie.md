# DUCO RF Gateway

## I2C Interface uitschakelen
GPIO-5 (D1) wordt gebruikt voor de interrupt die de CC1101 genereert. Deze pin wordt standaard gebruikt voor de I2C interface. Op de Hardware pagina dien je de pinnen te wijzigen of de I2C interface volledig uit te schakelen. 

<img src="https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/blob/master/Screenshots/installatie-gpio5-vrijmaken.jpg" width="500">

## Plugin instellen
De plugin configureert zichzelf wanneer de unit wordt aangemeld bij de ducobox. Zie de volgende wikipagina: [join commando](https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/wiki/Commando's#2-join-commando-join).


# DUCO serial Gateway
## Serial port uitschakelen
De Ducobox geeft random debug informatie op de seriële verbinding. Om te zorgen dat ESPeasy dit niet als commando's gaat verwerken dient de seriele poort uitgeschakeld te worden. Ga naar het tabblad 'Tools' en klik op 'Advanced'. Onder het kopje "Serial Settings" zet je het vinkje achter "Enable Serial port" uit.


<img src="https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/blob/master/Screenshots/installatie-serial-uitschakelen-stap1.jpg" width="350"> | <img src="https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/blob/master/Screenshots/installatie-serial-uitschakelen-stap2.jpg" width="350">

## Plugin instellen
Voeg de Duco serial gateway toe onder het tabblad 'devices'. Vul op de 'task settings' pagina de volgende twee velden in: Ducobox nodenumber en CO2 controller nodenumber. Het nummer van de ducobox is altijd 1. Het nummer van de CO2 is afhankelijk van de configuratie 2, 3, 4 of hoger.
