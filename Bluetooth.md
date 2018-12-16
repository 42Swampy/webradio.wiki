### Bluetooth-Geräte koppeln:   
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

nach Kernel-Update:
* `sudo nano /lib/systemd/system/bluealsa.service`
* Zeile "ExecStart=/usr/bin/bluealsa" mit " --profile=a2dp-sink" ergänzen
