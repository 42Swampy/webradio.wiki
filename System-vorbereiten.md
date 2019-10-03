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
* Dateien in das eigene Homeverzeichnis kopieren:      
  https://github.com/42Swampy/webradio/tree/master/home/pi    
  _(~/wlan/wlan.sh nur nötig bei meinem alten Wlan-Stick: Edimax EW-7612UAn v1 (0bda:8172/Realtek RTL8191SU) / funktioniert nur bis Kernel 4.14)_    
   
* Auf neueres usbmount aktualisieren:      
  ```{r}
  sudo apt install ~/usbmount/usbmount_0.0.24_all.deb   
  ```     

* Dateien in entsprechende Verzeichnisse kopieren       
  https://github.com/42Swampy/webradio/tree/master/Systemdateien    
  * /usr/share/alsa/alsa.conf (Nur bei USB-Soundkarte)
  * /etc/rc.local (nur bei Autostart mit alter Methode / webradio.service braucht hierfuer nicht kopiert werden)     
  * /etc/mpd.conf    
  * /lib/systemd/system/webradio.service (Autostart mit systemd)   
  * /lib/systemd/system/bluealsa.service     
  * /lib/systemd/system/systemd-udevd.service   
   
* Autostart ueber systemd einrichten:   
   ```{r}
   sudo chmod 644 /lib/systemd/system/webradio.service   
   sudo systemctl daemon-reload    
   sudo systemctl enable webradio.service
   
* Basislautstaerke in alsamixer erhoehen:    
  `alsamixer`    
