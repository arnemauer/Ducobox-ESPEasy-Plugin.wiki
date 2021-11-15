> :warning: **LET OP**: De afstand tussen de gateway en de ducobox moet minimaal 60cm zijn voor een goede werking! Wanneer twee radio's dicht bij elkaar staan dan kunnen ze elkaar niet verstaan en kun je de Ducobox niet aansturen.

# Benodigde hardware:
- WEMOS D1 of een ander ESP8266 variant
- Mini Micro JST 2.0 PH 5-Pin Connector plug met Draden

|DUCOBOX (left to right)    |ESP pins|Description                                        |
|:--------------------------|:-------|:--------------------------------------------------|
|1 - TX                     |RX      | TX => RX                                          |
|2 - RX                     |TX      | RX => TX                                          |
|3 - Ground (with resistor) |x       | Ground                                            |  
|4 - Ground                 |GND     | Ground connection                                 |
|5 - 3.3v power             |x       | Power from ducobox (don't use)                    |

![alt text](https://github.com/arnemauer/Ducobox-ESPEasy-Plugin/raw/master/Screenshots/DUCOBOX-CONNECTOR.jpg)
