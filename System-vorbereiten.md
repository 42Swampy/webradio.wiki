_(Diese Anleitung wird gerade staendig ueberarbeitet, da ich das Programm gerade unter Raspbian Buster einrichten moechte._
_Bitte zu diesem Zeitpunkt noch nicht den Anweisungen folgen!)_

### System vorbereiten:

Basis: Raspbian Lite (Buster)

Mit `sudo raspi-config` die ueblichen Einstellungen vornehmen und Partition vergroessern
   
* Headless Betrieb:  
  In Bootpartition leere Datei `ssh` und `wpa_supplicant.conf` mit folgendem Inhalt erstellen:
  ```{r}country=DE
  ctrl_interface=/var/run/wpa_supplicant
  network={
    ssid="Netzwerk Name"
    psk="WLAN Passwort"
  }
  ```   

* Noetige Programme und Bibliotheken installieren:
  ```{r}
  sudo apt update  
  sudo apt upgrade 
  sudo apt install mpd mpc python3-feedparser python3-rpi.gpio usbmount ansiweather bluealsa bluetooth   
* Weitere Schritte:
  ```{r}
  sudo adduser pi bluetooth
  sudo newgrp bluetooth
  ```     
* Dateien in das eigene Homeverzeichnis kopieren      
  https://github.com/42Swampy/webradio/tree/master/home/pi    
  _(~/wlan/wlan.sh nur nötig bei meinem alten Wlan-Stick: Edimax EW-7612UAn v1 (0bda:8172/Realtek RTL8191SU) / funktioniert nur bis Kernel 4.14)_    

* Dateien in entsprechende Verzeichnisse kopieren       
  https://github.com/42Swampy/webradio/tree/master/Systemdateien    
  /usr/share/alsa/alsa.conf (Nur bei USB-Soundkarte)       
  /etc/mpd.conf    
  /etc/rc.local  
  /lib/systemd/system/bluealsa.service     
  /lib/systemd/system/systemd-udevd.service   
* Basislautstaerke in alsamixer erhoehen    
  `alsamixer`    
