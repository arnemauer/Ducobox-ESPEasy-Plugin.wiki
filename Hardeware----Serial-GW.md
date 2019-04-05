# Benodigde hardware:
- WEMOS D1 of een ander ESP8266 variant
- Mini Micro JST 2.0 PH 5-Pin Connector plug met Draden

Ducobox connection (from left to right):
**1. TX **  | **2. RX  **| 3. Ground (with resistor) | **4. Ground** | 5. 3.3v power (dont use)


|DUCOBOX (left to right)    |ESP pins|Description                                        |
|:--------------------------|:-------|:--------------------------------------------------|
|1 - TX                     |RX      | TX => RX                                          |
|2 - RX                     |TX      | RX => TX                                          |
|3 - Ground (with resistor) |x       | Ground                                            |  
|4 - Ground                 |GND     | Ground connection                                 |
|5 - 3.3v power             |x       | Power from ducobox (don't use)                    |
