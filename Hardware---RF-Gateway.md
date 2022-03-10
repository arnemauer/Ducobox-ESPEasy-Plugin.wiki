> :warning: **LET OP**: De afstand tussen de gateway en de ducobox moet minimaal 60cm zijn voor een goede werking! Wanneer twee radio's dicht bij elkaar staan dan kunnen ze elkaar niet verstaan en kun je de Ducobox niet aansturen.

Voor het communiceren met de Ducobox heb je een ESP8266 (bijvoorbeeld een WEMOS D1) en een Texas Instruments CC1101 radio module op 868mhz nodig. Deze module kun je op diverse websites aanschaffen. Let er bij het kopen van een radio module op dat je een module koopt voor 868mhz. Er zijn namelijk ook modules voor 315mhz, 433mhz en 915mhz. Deze zijn niet bruikbaar voor het aansturen van je Ducobox. 

# Benodigde hardware:
- WEMOS D1 of een ander ESP8266 variant
- CC1101 868Mhz transmitter


De CC1101 module sluit je volgens onderstaand schema.
|CC11xx pin    |ESP pins|Description                                        |
|:-------------|:-------|:--------------------------------------------------|
|1 - VCC       |VCC     |3v3                                                |
|2 - GND       |GND     |Ground                                             |
|3 - MOSI      |13=D7 (GPIO13)  |Data input to CC11xx                               |  
|4 - SCK       |14=D5  (GPIO14) |Clock pin                                          |
|5 - MISO/GDO1 |12=D6  (GPIO12) |Data output from CC11xx / serial clock from CC11xx |
|6 - GDO2      |04=D1 (GPIO5)   |output as a symbol of receiving or sending data    |
|7 - GDO0      |X       |output as a symbol of receiving or sending data    |
|8 - CSN       |15=D8 (GPIO15)  |Chip select / (SPI_SS)                             |

