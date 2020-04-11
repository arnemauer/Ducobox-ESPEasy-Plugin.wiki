Espeasy heeft een aantal standaardinstellingen die conflicteren met de plugins. Wanneer je geen gebruik maakt van de .bin firmware maar de broncode zelf gaat compileren dan moet je een aantal extra stappen nemen voordat je de plugins kan instellen. 

## I2C Interface uitschakelen (indien je niet gecompileerde firmware gebruikt)
GPIO-5 (D1) wordt gebruikt voor de interrupt die de CC1101 genereert. Deze pin wordt standaard gebruikt voor de I2C interface. Op de Hardware pagina dien je de pinnen te wijzigen of de I2C interface volledig uit te schakelen. 

<img src="https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/blob/master/Screenshots/installatie-gpio5-vrijmaken.jpg" width="500">