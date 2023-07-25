## 1. Het lukt niet om de gateway aan te melden op de Ducobox / De gateway heeft wel een adres ontvangen maar reageert niet op het veranderen van de ventilatiestand via de gateway

Indien het niet lukt om de gateway te koppelen, check de onderstaande lijst:
* Staat de Ducobox in installermode tijdens het koppelen?
* Is de afstand tussen de Ducobox en de gateway MINIMAAL 1 meter?

## 2. De gateway is onbereikbaar
* Maak de kabel naar de Ducobox los en controleer of de gateway weer bereikbaar is.
Wanneer er geen seriële plugin actief is gaan de Ducobox en de gateway tegen elkaar praten. De ducobox zegt "dit commando ken ik niet" waarna de gateway reageert met "commando 'dit commando ken ik niet' ken ik niet", waarna de ducobox daar weer op reageert. Dit berichtenverkeer gaat zo snel dat de gateway via wifi niet meer bereikbaar is. Je kan dit oplossing door een taak met de seriële plugin te activeren. 


## 3. De ESP8266 crashed regelmatig.
Mogelijke oorzaken:
* onstabiele voeding/adapter -> vervang de adapter door een kwalitatief goede adapter die minimaal 1A kan leveren
* slechte kwaliteit kabel -> gebruik een zo kort mogelijke kwalitatieve kabel 
* Heb je een Wemos D1 clone via Aliexpress gekocht? Om het product zo goedkoop mogelijk te maken gaat zo'n chinees kijken waar hij de kosten kan drukken. De voltage regulator is daar een van. De 4A2D voltage regulator levert maximaal 150mA. De ESP8266 gebruikt in piekmomenten 430mA. De CC1101 gebruikt tijdens het zenden 30mA. Er is dus veel te weinig stroom om alles stabiel te voeden. Ik heb zelf deze modules ook gebruikt en het vervelende is dat het lijkt alsof ze prima werken maar na verloop van tijd ga je vreemde problemen ervaren (uitval, corrupte memory, reboots, etc.).

Zie ook:
https://www.reddit.com/r/esp8266/comments/9itox8/survey_did_you_get_a_150ma_regulator_on_your/
https://www.letscontrolit.com/forum/viewtopic.php?t=6603


## 4. De plugin werkt niet zoals het moet
Wanneer een plugin niet werkt zoals het moet kun je in de weblog kijken voor foutmeldingen/berichten.
1. Om de weblog te activeren ga je naar het tabblad **Tools** -> **Advanced**. Zet "Web Log Level" op "debug" en klik op "Submit" om te gegevens op te slaan.
2. Open een apart browserscherm en ga naar het tabblad **Tools** -> **Log**.
3. In het andere browserscherm voer je de actie opnieuw uit. In het browserscherm met de weblog zie je nu berichten voorbij komen.
4. Als je er niet uitkomt maak een issue aan op Github en post de volledige weblog.



## 5. De Network Tool kan geen verbinding maken met de Ducobox.

1. Brand het blauwe ledje als je de kabel hebt ingeplugd? Zo niet, controleer de kabel.
2. Wordt de kabel wel herkend door je pc? Zie apparaatbeheer (rechtermuisknop op de windows startmenu, klik op apparaatbeheer):

![image](https://user-images.githubusercontent.com/268051/227467834-00adb8a9-04fb-4d1f-bb25-f6bc3bbaaf44.png)


Zo niet, 
- controleer of de kabel niet een power-only kabel is. Er zijn sommige goedkope kabels in omloop waarbij de data lijnen niet zijn aangesloten.
- staat er een onbekend apparaat in de apparaatlijst? Installeer de drivers: https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads




3. Gebruik putty (https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) of een andere seriële terminal om een seriele verbinding te starten. Gebruik de naam van compoort die je in apparaatbeheer terug kan vinden (bijvoorbeeld COM3) en baudrate 115200. Druk een aantal keer op enter totdat je een reactie krijgt.

Als je de duco network tool hebt gestart zie je dan wel een rood ledje knipperen? Dat kan even duren en het knipperen is heel kort dus je moet goed blijven kijken.