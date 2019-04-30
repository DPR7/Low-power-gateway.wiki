_**Door K-Jay op woensdag 30 december 2015**_ 

_Al langere tijd was ik van plan om mijn Raspberry Pi te gebruiken om mijn KlikAanKlikUit-ontvangers mee te bedienen._
_Een leuk knutselproject voor donkere avonden dat meteen wat bruikbare home automation oplevert._
_Wat wil een mens nog meer._

### Pimatic
Na enig inlezen besloot ik met pimatic te gaan werken. Pimatic is een open source home automation platform, heeft een actieve community, is uit te breiden met diverse plugins en kent een mooi systeem van regels, waarmee je acties aan triggers kunt koppelen. Uiteraard loopt er een draadje op GoT. 
Er zijn diverse alternatieven voor pimatic, zoals Domoticz en nog veel meer. 

### Stap 3: Arduino nano koppelen

Nu gaan we de sender en de receiver via de Arduino nano aan de Raspberry pi koppelen.

- Zet je pi uit: `sudo poweroff`
- Verbind de nano via USB met je pi. 
- Verbind de zender/ontvanger als volgt aan de nano:

**Ontvanger** (het brede blokje met 8 pinnen)
1. GND op pin 29 GND
2. DATA op pin 5 D2
3. VCC op pin 27 +5V

**Zender** (het smalle blokje met 4 pinnen)
1. VCC op pin 27 +5V
2. DATA op pin 7 D4
3. GND op png 29 GND

![De Arduino nano koppelen](https://static.tweakers.net/ext/f/nUqJZOx8svYBvTBEum6jdEqa/full.png)

- Zet je pi weer aan. 
- Check welk adres je nano heeft gekregen:
`cd /dev ' en ' ls -l ttyUSB? ` 

Waarschijnlijk krijg je als antwoord : ttyUSB0

### Bron :
[Hyperlink](https://k-jay.tweakblogs.net/blog/12485/domotica-met-pimatic-deel-1-draadloos-schakelen)





