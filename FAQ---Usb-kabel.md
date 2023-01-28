# De kabel werkt niet, wat nu?
1. Brand de blauwe led?
> Ja, ga naar stap 2
> Nee, 
* Probeer een andere usb-kabel. 

2. Wordt de kabel herkent in windows?
- Klik op het menu Start of op de zoekbalk.
- Typ cmd en dit zou een opdrachtprompt moeten openen.
- Type devmgmt.msc.
- Tik op Enter.
- Apparaatbeheer wordt geopend.

![apparaatbeheer](https://user-images.githubusercontent.com/268051/215266350-42ec387e-b3d4-4c37-b402-f33912555445.png)

- Klik "Poorten (COM & LPT)" open.
- Staat "Silicon Labs CP210x..." in de lijst? 
- Zo ja, onthoud poortnaam (COMx) en ga naar 3. 
- Zo nee, 
- Vervang de usb-kabel. Sommige usb-kabels zijn power only waarbij de datalijnen niet zijn aangesloten.
- Staat er een onbekend apparaat in de lijst. Installeer de drivers voor de CP210X.

3. 
