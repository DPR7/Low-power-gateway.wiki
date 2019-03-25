_Al langere tijd was ik van plan om mijn Raspberry Pi te gebruiken om mijn KlikAanKlikUit-ontvangers mee te bedienen._
_Een leuk knutselproject voor donkere avonden dat meteen wat bruikbare home automation oplevert._
_Wat wil een mens nog meer._

### Pimatic
Na enig inlezen besloot ik met pimatic te gaan werken. Pimatic is een open source home automation platform, heeft een actieve community, is uit te breiden met diverse plugins en kent een mooi systeem van regels, waarmee je acties aan triggers kunt koppelen. Uiteraard loopt er een draadje op GoT. 
Er zijn diverse alternatieven voor pimatic, zoals Domoticz en nog veel meer. 

### Stap 3: Arduino nano koppelen

Nu gaan we de sender en de receiver via de Arduino nano aan de Raspberry pi koppelen.

Zet je pi uit: `sudo poweroff`

Verbind de nano via USB met je pi. Verbind de zender/ontvanger als volgt aan de nano:

**Ontvanger** (het brede blokje met 8 pinnen)
* GND op pin 29 GND
* DATA op pin 5 D2
* VCC op pin 27 +5V

Domotica met pimatic, deel 1: draadloos schakelen
Door K-Jay op woensdag 30 december 2015 13:56 - Reacties (29)
Categorieën: Home automation, Raspberry pi, Views: 14.120

Al langere tijd was ik van plan om mijn Raspberry Pi te gebruiken om mijn KlikAanKlikUit-ontvangers mee te bedienen. Een leuk knutselproject voor donkere avonden dat meteen wat bruikbare home automation oplevert. Wat wil een mens nog meer. 
Deze blogpost bevat wat achtergrondinformatie, een stappenplan waarmee je zelf aan de slag kunt en een troubleshooting-lijst.

Pimatic
Na enig inlezen besloot ik met pimatic te gaan werken. Pimatic is een open source home automation platform, heeft een actieve community, is uit te breiden met diverse plugins en kent een mooi systeem van regels, waarmee je acties aan triggers kunt koppelen. Uiteraard loopt er een draadje op GoT. 
Er zijn diverse alternatieven voor pimatic, zoals Domoticz en nog veel meer. 

Don't shoot the messenger
Als Linux-n00b moest ik al mijn kennis opdoen via blogs, fora en wat trial-and-error. Een bijzonder leerzaam traject, dat wel. Alle uitgevoerde stappen heb ik bijgehouden in een document. En aangezien we in een participatiesamenleving leven, deel ik dat stappenplan via dit blog. Alles wat je hieronder leest, is dus ook ergens anders op internet terug te vinden. Ik heb het niet verzonnen, ik verdien geen credits, ik geef het alleen maar door. 

Genoeg inleiding. Aan de slag 
In deze blogpost behandel ik de installatie van pimatic en het schakelen van KlikAanKlikUit. Er is nog veel meer mogelijk: inmiddels doet mijn domoticasysteem het volgende:
verlichting (automatisch) schakelen
bewegingsdetectie
notificatie van deurbel op mobiele telefoon, inclusief een snapshot van de beveiligingscamera
temperatuurmonitoring
monitoring van elektriciteitsverbruik
monitoring van status van diverse apparaten
tonen of deur/raam open/gesloten is
… en nog veel meer in de planning
pimatic gui
Screenshot van mijn pimatic gui


Voorbereiding: wat heb je nodig
1 Raspberry Pi + SD-kaart 
Op Raspberry Pi model A en B werkt pimatic, ik heb geen ervaring met de Pi Zero, maar dat zal ook wel lukken. Je hebt een SD-kaartje van minstens 8GB nodig. Overal te koop. 

1 Arduino nano (-kloon) 
Deze filtert de ruis uit het 433-MhZ signaal weg. Kost ongeveer $3 op Ebay. 

1 receiver/sender kit 
Om het 433-MhZ signaal te verzenden en ontvangen. Kost ongeveer $5 op Ebay. 

Breadboard en jumper wires. Ook op Ebay te krijgen. 


Stap 1: Raspbian installeren
Je Pi heeft een besturingssysteem nodig. Download de nieuwste versie van Raspbian. Zet het img-bestand ergens op je computer. Gebruik het open-source programma win32diskimager om de image op je SD-kaartje te zetten. 

Stop de SD-kaart in je Pi en start deze op. Gebruik PuTTY of een ander programma om via ssh op de Pi in te loggen. Default login voor Raspbian is pi/raspberry. 

We gaan eerst een paar zaken configureren. Geef het volgende commando: 
sudo raspi-config 

en pas de volgende zaken aan:
Expand filesystem (zo wordt de hele SD-kaart gebruikt)
Change user password (voor de veiligheid)
Internationalisation Options -> Change timezone
Advanced options -> memory split (GPU op 16 MB zetten)
Advanced options -> Update
Reboot de Pi 
sudo reboot 

en werk de Raspbian-installatie bij: 
sudo apt-get update 
sudo apt-get upgrade 


Zo. Nu hebben we Raspbian geïnstalleerd, geconfigureerd en bijgewerkt. Het begin is er.


Stap 2: Pimatic installeren en configureren
Ga naar http://pimatic.org/guide/getting-started/installation/ en volg de stappen. Dit spreekt redelijk voor zich, bij sommige stappen heb ik een paar opmerkingen. 

Installation (installeren van pimatic) 

Configuration
Open het config.json-bestand met de nano-editor:
sudo nano config.json 

en voer een wachtwoord in voor de user "admin". Anders wil pimatic niet starten. 
Sluit nano af het ctrl+x, bevestig met y en enter.

Running
Als je voor het eerst het commando 
sudo node_modules/pimatic/pimatic.js 

opgeeft, zal pimatic gaan starten. Dit duurt even. Je weet dat pimatic succesvol is gestart als er staat "listening for http request on port 80…". Je kunt nu naar de gui gaan door het ip-adres van je Raspberry pi in een browser te benaderen. 

Autostarting
Voer deze stappen uit om pimatic automatisch te laten starten. Wel zo handig.

Als alles goed is gegaan zie je nu de lege GUI van pimatic. We zijn weer een stap verder!


Stap 3: Arduino nano koppelen
Nu gaan we de sender en de receiver via de Arduino nano aan de Raspberry pi koppelen.
Zet je pi uit: 
sudo poweroff 


Verbind de nano via USB met je pi. Verbind de zender/ontvanger als volgt aan de nano: 

Ontvanger (het brede blokje met 8 pinnen)
GND op pin 29 GND
DATA op pin 5 D2
VCC op pin 27 +5V

**Zender** (het smalle blokje met 4 pinnen)
* VCC op pin 27 +5V
* DATA op pin 7 D4
* GND op png 29 GND.


 



 
