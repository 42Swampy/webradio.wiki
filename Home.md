# Willkommen zur WIKI meines Webradios!

Frontansicht:
![Frontansicht](https://github.com/42Swampy/webradio/blob/master/Bilder_Wiki/Front.jpg)

Radio komplett:
![Radio_komplett](https://github.com/42Swampy/webradio/blob/master/Bilder_Wiki/Radio_komplett.jpg)

Radio Innenansicht:
![Innenansicht](https://github.com/42Swampy/webradio/blob/master/Bilder_Wiki/Innenansicht.jpg)

Radio Breadboard:
(Display 20x4 statt 16x2 / Raspberry Pi Zero statt Raspberry Pi 1B)
![Versuchsaufbau_Steckplatine](https://github.com/42Swampy/webradio/blob/master/Bilder_Wiki/Versuchsaufbau_Steckplatine.jpg)

Radio Platine:
![Versuchsaufbau_Platine](https://github.com/42Swampy/webradio/blob/master/Bilder_Wiki/Versuchsaufbau_Platine.jpg)

**Gehaeuse:**

Bauplaene Gehaeuse:    
https://github.com/42Swampy/webradio/tree/master/Gehaeuse    
(Unterschiede im fertigen Modell: Dickerer Holzrahmen (Ober-, Unterseite und Seitenteile) in dem das Frontpanel und die Rueckseite eingefasst sind. Stabilität wurde dadurch erhöht und es konnte auf die Leisten verzichtet werden.)

**Bauteile / Werte:**

* 1 * NPN-Transistor BC337-16
* 5 * 1kΩ Widerstand
* 1 * 470Ω Widerstand
* 1 * 100Ω Widerstand
* 1 * 222Ω Widerstand
* 1 * RGB LED (RGB-LED, 5 mm, 4000 ... 8000 mcd, 4-Pin)
* 1 * LCD 204B BL (LCD Dot-Matrix-Modul, 4x20 Zeichen, blau)
* 1 * Stiftleiste (2,54 mm, 1X16, gerade)
* 1 * Stiftleiste (2x13pol, gerade, RM 2,54)
* 1 * SNT MW60-DA (Schaltnetzteil, geschlossen, 5V+12V/60W)    

**Schaltplan:**

https://github.com/42Swampy/webradio/blob/master/Schaltplan.pdf

**System vorbereiten:**

Basis: Raspbian Lite (Stretch)

`sudo apt-get update`    
`sudo apt-get upgrade`    
`sudo apt-get install mpd`    
`sudo apt-get install mpc`    
`sudo apt-get install python3-feedparser`    
`sudo apt-get install python3-rpi.gpio`    
`sudo apt-get install pmount`    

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
