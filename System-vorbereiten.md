### System vorbereiten:

Basis: Raspbian Lite (Stretch)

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
  sudo apt-get update  
  sudo apt-get upgrade 
  sudo apt-get install alsa-base   
  sudo apt-get install alsa-utils   
  sudo apt-get install mpd    
  sudo apt-get install mpc    
  sudo apt-get install python3-feedparser    
  sudo apt-get install python3-rpi.gpio    
  sudo apt-get install pmount     
  sudo apt-get install bluealsa   
  sudo apt-get install bluetooth
  sudo apt-get install ansiweather    
  sudo apt-get install ntfs-3g hfsutils hfsprogs      
  ```     
* Weitere Schritte:
  ```{r}
  sudo adduser pi bluetooth
  sudo newgrp bluetooth
  ```     
* Dateien in das eigene Homeverzeichnis kopieren      
  https://github.com/42Swampy/webradio/tree/master/home/pi    
  (./wlan/wlan.sh nur nötig bei meinem alten Wlan-Stick: Edimax EW-7612UAn v1 (0bda:8172/Realtek RTL8191SU) / funktioniert nur bis Kernel 4.14)    

* Dateien in entsprechende Verzeichnisse kopieren       
  https://github.com/42Swampy/webradio/tree/master/Systemdateien    
  /usr/share/alsa/alsa.conf (Nur bei USB-Soundkarte)   
  /usr/local/bin/cpmount     
  /etc/mpd.conf    
  /etc/rc.local    
  /etc/udev/rules.d/usbstick.rules    
  /lib/systemd/system/usbstick-handler@.service    
  /lib/systemd/system/bluealsa.service    
   
`sudo chmod 0777 /usr/local/bin/cpmount`
