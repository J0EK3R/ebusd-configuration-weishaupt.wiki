# FHEM - Home Automatisation Server
I'm using [FHEM](https://fhem.de/) as home automatisation server.
One of FHEM's tasks is to receive and store informations about states and temperatures of my heating system published by ebusd.  
In the past I polled these messages from FHEM with a 10-seconds-timer over an [ECMD](https://fhem.de/commandref.html#ECMD) device connected to ebusd's tcp-command-interface.  
Now I've found a better way to get the informations: ebusd's ability to connect a MQTT-broker!

# ebusd and MQTT
The lates version of ebusd is able to connect an MQTT-broker. ([link](https://github.com/john30/ebusd/wiki/3.3.-MQTT-client))

# ebusd parameters for MQTT
I've tried a lot to get the best setup for my needs...  
Here are the MQTT related options I'm using:  
* `--mqtthost=localhost`  
This is the default - the MQTT-broker is running on the same system.
* `--mqttport=1883`  
This is the default MQTT-port.
* `--mqtttopic=ebusd/%circuit/%name/%field`  
The default is just to set the **ebusd** prefex. This means that ebusd publishes messages as complete structures containing all of its fields.  
I am setting the topic path including the additional parameter **%field**. This means that ebusd publishes each single field of any message. Now it is possible to subscribe a single field and it is much easier to get the field's value.

