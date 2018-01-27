`sudo apt-get install pmount`

### Hinzufügen/Ändern: /etc/udev/rules.d/usbstick.rules

ACTION=="add", KERNEL=="sd[a-z][0-9]", TAG+="systemd", ENV{SYSTEMD_WANTS}="usbstick-handler@%k"

### Hinzufügen/Ändern: /lib/systemd/system/usbstick-handler@.service

[Unit]  
Description=Mount USB sticks  
BindsTo=dev-%i.device  
After=dev-%i.device  

[Service]  
Type=oneshot  
RemainAfterExit=yes  
ExecStart=/usr/local/bin/cpmount /dev/%I  
ExecStop=/usr/bin/pumount /dev/%I  

### Hinzufügen/Ändern: /usr/local/bin/cpmount

#!/bin/bash  
if mountpoint -q /media/usb1  
then  
   if mountpoint -q /media/usb2  
   then  
      if mountpoint -q /media/usb3  
      then  
         if mointpoint -1 /media/usb4  
         then  
             echo "No mountpoints available!"  
             #You can add more if you need  
         else  
             /usr/bin/pmount --umask 00 -noatime -w --sync $1 usb3  
         fi  
      else  
         /usr/bin/pmount --umask 000 --noatime -w --sync $1 usb2  
      fi  
   else  
      /usr/bin/pmount --umask 000 --noatime -w --sync $1 usb1  
   fi  
else  
   /usr/bin/pmount --umask 000 --noatime -w --sync $1 usb0  
fi  


`sudo chmod 0777 /usr/local/bin/cpmount`

(gefunden auf https://raspberrypi.stackexchange.com/questions/66169/auto-mount-usb-stick-on-plug-in-without-uuid)