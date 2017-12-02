[frontail](https://www.npmjs.com/package/frontail) is a pretty nice tool for streaming logfiles to the browser.

# Installation
To install **frontail** just enter the following command as superuser:  
```
npm i frontail -g
```  
## frontail as a service
To run **frontail** as a service you have to create a so-called **service unit** as a file in _/etc/systemd/system/frontail.service_
```
[Unit]
Description=Frontail instance, reachable at http://%H:9001
Documentation=https://github.com/mthenw/frontail

[Service]
Type=simple
ExecStart=/usr/bin/frontail -p 9001 -l 2000 -n 200 /var/log/ebusd.log
Restart=always
User=root
Group=root
Environment=PATH=/usr/bin/
Environment=NODE_ENV=production
WorkingDirectory=/usr/bin/

[Install]
WantedBy=multi-user.target
```  
Now you have to enable the new **service unit** **frontail** [[English](https://www.freedesktop.org/wiki/Software/systemd/)[Deutsch](https://wiki.ubuntuusers.de/systemd/Service_Units/)]
```
pi@raspberry:/ $ sudo systemctl enable frontail
Created symlink /etc/systemd/system/multi-user.target.wants/frontail.service → /etc/systemd/system/frontail.service.
```  
Now frontail will start automatically with your system.  
To start the service manually just enter this command
```
pi@raspberry:/ $ sudo service frontail start
```  

