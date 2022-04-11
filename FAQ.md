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