# frontail
[frontail](https://www.npmjs.com/package/frontail) is a pretty nice tool for streaming logfiles to the browser.  
I use it to watch ebusd's logfile from my laptop.  

[[/images/frontail.ebusd.png|frontail.ebusd]]  

## Installation
To install **frontail** just enter the following command as superuser:  
```
npm i frontail -g
```  
## frontail as a service
To run **frontail** as a service you have to create a so-called **service unit** as a file in  
_/etc/systemd/system/frontail.ebusd.service_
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
Now you have to enable the new **service unit** _frontail_ [[English](https://www.freedesktop.org/wiki/Software/systemd/)|[Deutsch](https://wiki.ubuntuusers.de/systemd/Service_Units/)]
```
pi@raspberry:/ $ sudo systemctl enable frontail.ebusd
Created symlink /etc/systemd/system/multi-user.target.wants/frontail.ebusd.service → /etc/systemd/system/frontail.ebusd.service.
```  
Now **frontail** will start automatically as **service** of your system.  

To start the service manually just enter this command
```
pi@raspberry:/ $ sudo service frontail.ebusd start
```  
## multiple service instances
It is possible to run multiple service instances of **frontail** to stream other files to the browser.  
Just create another **service unit** - i.e. frontail.messages to stream /var/log/messages.  
**Attention:** _be shure to configure another http-port!_