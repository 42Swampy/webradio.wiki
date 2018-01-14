# Willkommen zur WIKI meines Webradios!

### Frontansicht:
![Frontansicht](https://github.com/42Swampy/webradio/blob/master/Bilder_Wiki/Front.jpg)

### Radio komplett:
![Radio_komplett](https://github.com/42Swampy/webradio/blob/master/Bilder_Wiki/Radio_komplett.jpg)

### Radio Innenansicht:
![Innenansicht](https://github.com/42Swampy/webradio/blob/master/Bilder_Wiki/Innenansicht.jpg)

## Radio Breadboard (für die ersten Versuche):
(Display 20x4 statt 16x2 / Raspberry Pi Zero statt Raspberry Pi 1B)
![Versuchsaufbau_Steckplatine](https://github.com/42Swampy/webradio/blob/master/Bilder_Wiki/Versuchsaufbau_Steckplatine.jpg)

### Radio Platine:   
![Versuchsaufbau_Platine](https://github.com/42Swampy/webradio/blob/master/Bilder_Wiki/Versuchsaufbau_Platine.jpg)

## Gehäuse:

Baupläne Gehäuse:    

https://github.com/42Swampy/webradio/tree/master/Gehaeuse    
(erstellt mit LibreCAD)
    
Unterschiede im fertigen Modell: Dickerer Holzrahmen (Ober-, Unterseite und Seitenteile) in dem das Frontpanel und die Rückseite eingefasst sind. Stabilität wurde dadurch erhöht und es konnte auf die Leisten verzichtet werden.

## Schematische Darstellung:    

https://github.com/42Swampy/webradio/tree/master/Schema/Schema_Radio.pdf    
(erstellt mit Dia)

## Bauteile / Werte:

### Platine:
* 1 * Punkt-Streifenrasterplatine (Hartpapier, 160x100mm)
* 1 * Stiftleiste (2,54 mm, 1X16, gerade)
* 3 * Stiftleiste (2,54 mm, 2X2, gerade)
* 1 * Stiftleiste (2x13pol, gerade, RM 2,54)
* 1 * NPN-Transistor BC337-16
* 5 * 1kΩ Widerstand
* 1 * 470Ω Widerstand
* 1 * 100Ω Widerstand
* 1 * 222Ω Widerstand
* Viele Drahtbrücken

### Weitere Elektronik:
* 1 * RGB LED (RGB-LED, 5 mm, 4000 ... 8000 mcd, 4-Pin)
* 1 * LCD 204B BL (LCD Dot-Matrix-Modul, 4x20 Zeichen, blau)
* 1 * Stiftleiste (2,54 mm, 1X16, gerade)
* 2 * Pfostenbuchse (26-polig, mit Zugentlastung)
* 1 * Flachbandkabel (AWG28, 26-pol., grau, 3m-Ring)
* 1 * SNT MW60-DA (Schaltnetzteil, geschlossen, 5V+12V/60W)
* 2 * VIS FR 8-8 (VISATON Breitbandlautsprecher, 8cm)
* 2 * VIS SG 1138 (VISATON Schutzgitter für VIS FRS 8)
* 1 * LOGILINK UA0141A (Logilink USB 2.0 Hub 4-Port mit Netzteil, Metall)
* 1 * EDI EW-7612UAN v1 (300 MBit/s WLan b/g/n - USB 2.0 Adapter)
* 1 * Nano-Bluetooth-USB-Adapter
* 1 * WIPPE 1801.6115 (Wippschalter, 1-pol, AUS, schwarz I-O)
* 4 * T 9141 RT (Taster, Schließer 1-polig, unbeleuchtet, rot)
* 1 * Netzkabeleinbaustecker (Euro. Ausführung)
* 1 * Netzzuleitung (m. Eurostecker, schwarz, 1,3 m)
* 1 * Creative Sound Blaster Play! (Soundkarte - 16-Bit)
* 1 * DROK® TA2024B Digital Audio Verstärker-Brett HIFI AMP-Modul 2 Kanal 3A/12V Stromversorgung mit 2200uF/16V große elektrische Kapazität für Computer PC-Lautsprecher DIY 
* 1 * Raspberry Pi Zero
* 1 * 40pol. Stiftleiste, gerade, RM 2,54
* 12 * Flexible Drahtbrücken,15cm,Buchse-Buchse
* 1 * KNOPF 14-6 SW (Drehknopf ohne Markierung für 6mm-Achse)
* 1 * DECKEL 14M RT (Abdeckkappe für KNOPF 14...)
* 1 * EBF A-5 S (Einbaufassung, 5mm, Aussenreflektor, schwarz)
* 4 * RING 9242 (Sicherungsring für Taster der Serie 0041.xx)
* 1 * Massetrennfilter, SNI-1/3.5 Entstörfilter 3.5mm Klinke Ground Loop Isolator
* div. Kabel und Stecker für die Verbindungen


## Schaltplan:

https://github.com/42Swampy/webradio/blob/master/Schaltplan/Schaltplan.pdf    
(erstellt mit KiCad)

## System vorbereiten:

Basis: Raspbian Lite (Stretch)

`sudo apt-get update`    
`sudo apt-get upgrade`    
`sudo apt-get install mpd`    
`sudo apt-get install mpc`    
`sudo apt-get install python3-feedparser`    
`sudo apt-get install python3-rpi.gpio`    
`sudo apt-get install pmount`    
`sudo apt-get install bluealsa`

* Dateien in das eigene Homeverzeichnis kopieren      
  https://github.com/42Swampy/webradio/tree/master/home/pi    
  (./wlan/wlan.sh nur nötig bei meinem Wlan-Stick: Edimax EW-7612UAn v1 (0bda:8172/Realtek RTL8191SU))    

* Dateien in entsprechende Verzeichnisse kopieren       
  https://github.com/42Swampy/webradio/tree/master/Systemdateien    
  /usr/share/alsa/alsa.conf (Nur bei USB-Soundkarte)    
  /etc/mpd.conf    
  /etc/rc.local    
  /etc/udev/rules.d/usbstick.rules    
  /lib/systemd/system/usbstick-handler@.service    
  /usr/local/bin/cpmount     

`sudo chmod 0777 /usr/local/bin/cpmount`

* Bluetooth-Geräte koppeln:   
  `bluetoothctl` 
  (in der Konsole starten)
  * power on
  * default-agent
  * agent on
  * pairable on
  * scan on
  * scan off
  * pair xx:xx:xx:xx:xx:xx (MAC-Adresse vom Bluetoothgerät, welches bei "scan on" angezeigt wird)
  * trust xx:xx:xx:xx:xx:xx
  * connect xx:xx:xx:xx:xx:xx
  * exit
