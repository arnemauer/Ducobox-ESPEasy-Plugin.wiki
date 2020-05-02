De Duco Network Tool is een programma waarmee je via een computer de ducobox kan uitlezen en configureren. De software is gratis te downloaden op de Duco website: [https://www.duco.eu/download-network-control-tool](https://www.duco.eu/download-network-control-tool). <br />

Voor het uitlezen van de de Ducobox is een usb kabel nodig die alleen verstrekt wordt aan monteurs. De kabel is echter ook makkelijk zelf te maken (zie [DUCO Network tool - kabel maken](https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/wiki/DUCO-Network-tool,-Kabel-maken)).

## Gateway als usb kabel (Versie 5 en hoger)
In Ventilation Gateway versie 5 en hoger zit een extra chip waarmee de gateway zich kan gedragen als usb kabel die je voor de Duco Network Tool kan gebruiken. Je kan deze functie inschakelen op de configuratiepagina van de Serial Gateway-plugin. 

Ben je geïnteresseerd in een volledige gateway? Dan kun je hier je gegevens achterlaten: https://forms.gle/QiHtNV9kgV45jKJh8.

* Ga naar het tabblad **'Devices'** 
* Zoek de Serial Gateway-plugin en klik op **'Edit'**
* Vink **'Disable gateway serial to use gateway as usb-cable for network tool'** aan

   <table><tr><td><img src="https://raw.githubusercontent.com/arnemauer/Ducobox-ESPEasy-Plugin/master/Screenshots/manual/sergw_configureren_usb_kabel.png" width="500"></td></tr></table>

* Klik op **'Submit'**

Alle seriële plugins zijn nu automatisch uitgeschakeld en zullen geen data meer opvragen bij de Ducobox. 

* Sluit de gateway aan op een pc of laptop
* Start de Duco Network Tool 

## Screenshots
In de onderstaande screenshots zie je hoe de gateway als CO2 sensor is aangemeld bij de ducobox.

![alt text](https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/raw/master/Screenshots/CO2sensorpage.png)


![alt text](https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/raw/master/Screenshots/devicetable.png)


![alt text](https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/raw/master/Screenshots/network.png)