## Commando's:

# **1. Verander ventilatiemode 

**commando**: **VENTMODE**,**_mode_**,**_override_**

* mode = AUTO, LOW, MIDDLE, HIGH, NOTHOME
* override = percentage 0 - 100% 

LET OP: dit percentage wordt overgenomen ongeacht de ventilatiemodus.

# **2. Join commando**: JOIN

**commando**: **JOIN**

Om de unit toe te voegen aan de ducobox dient op de ducobox de 'installer mode' geactiveerd te worden. 'Installer mode' kan geactiveerd worden door de ‘INST’ knop van de DucoBox Silent in te drukken. Wanneer de LED op de master unit begint groen te knipperen, is ‘Installer mode’ actief. Dit kan ook via een bestaande component. Zie daarvoor de handleiding.

Hierna kan het join commando gegeven worden aan de unit. De unit ontvangt automatisch het juiste netwerk ID en node nummer. Controleer de weblog voor eventuele fouten.

Zie voor meer informatie de [handleiding van Duco.](http://www.duco.eu/Wes/CDN/1/Attachments/installatiehandleiding-DucoBox-Silent-17xxxx_636728646027307934.pdf).

# **3. Disjoin commando**: DISJOIN

**commando**: **DISJOIN**

Om de unit af te melden bij de ducobox kun je het disjoin commando geven aan de unit. De unit zal zichzelf afmelden bij de ducobox en het netwerk ID en node nummer verwijderen na succesvolle afmelding.