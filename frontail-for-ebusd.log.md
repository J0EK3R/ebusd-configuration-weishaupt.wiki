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

## frontail Highlighting
It is possible to enable highlighting of defined words or even lines.  
I have created highligh-definitions for the ebusd-logfile.  

First create a directory /etc/frontail
```
pi@fhem:/ $ sudo mkdir /etc/frontail
``` 
Then create the definition file for the ebusd-log with an editor:  
_/etc/frontail/ebusd.json_
```
{
    "lines": {
        "err": "color: red;",
        "[bus notice]": "background-color: lightblue; color: black;"
    }
}
```
  
Then you have to add the highlight-parameter to the frontail service.  
Change the _ExecStart_ for die **service unit** like this:  
_/etc/systemd/system/frontail.ebusd.service_
```
ExecStart=/usr/bin/frontail -p 9001 -l 2000 -n 200 --ui-highlight --ui-highlight-preset /etc/frontail/ebusd.json /var/log/ebusd.log
```  
After a change in the **service unit** you have to restart the service:  
```
pi@raspberry:/ $ sudo systemctl stop frontail.ebusd
Warning: frontail.ebusd.service changed on disk. Run 'systemctl daemon-reload' to reload units.
pi@raspberry:/ $ sudo systemctl daemon-reload
pi@raspberry:/ $ sudo systemctl start frontail.ebusd
```
[[/images/frontail.ebusd.highlight.png|frontail.ebusd]]  