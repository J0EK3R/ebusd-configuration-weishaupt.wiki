# FHEM - Home Automatisation Server
I'm using [FHEM](https://fhem.de/) as home automatisation server.
One of FHEM's tasks is to receive and store informations about states and temperatures of my heating system published by ebusd.  
In the past I polled these messages from FHEM with a 10-seconds-timer over an [ECMD](https://fhem.de/commandref.html#ECMD) device connected to ebusd's tcp-command-interface.  
Now I've found a better way to get the informations: ebusd's ability to connect a MQTT-broker!

# ebusd and MQTT
The lates version of ebusd is able to connect an MQTT-broker. ([link](https://github.com/john30/ebusd/wiki/3.3.-MQTT-client))

# ebusd parameters for MQTT
I've tried a lot to get the best setup for my needs...  
Here are the MQTT related options of ebusd I'm using:  
* `--mqtthost=localhost`  
This is the default - the MQTT-broker is running on the same system.
* `--mqttport=1883`  
This is the default MQTT-port.
* `--mqtttopic=ebusd/%circuit/%name/%field`  
The default is just to set the **ebusd** prefex. This means that ebusd publishes each of it's defined message as single MQTT-topic containing all of the message's fields. The subscriber has to devide the message-structure to the single information he wants.  
I am setting the topic path including the additional parameter **%field**. This means that ebusd publishes each single field of any defined message as single MQTT-topic. Now it is possible to subscribe a single field and so it is much easier to get the field's value.
* `--mqttjson`  
I played around with this option to publish in JSON format. The disadvantage was that I had to post-process the received messages in FHEM to get the wanted information. I was using FHEM's [expandJASON](https://fhem.de/commandref.html#expandJSON) module.  
**Till now, I'm not using this option.**  
# FHEM - MQTT and MQTT_DEVICE
The [MQTT](https://fhem.de/commandref.html#MQTT) device provides the connection to the MQTT-broker.  
My definition in FHEM looks like this:
```
defmod Mosquitto MQTT localhost:1883
attr Mosquitto room Mosquitto
```
The subscribtion of a MQTT-topic is done by FHEM's module [MQTT_DEVICE](https://fhem.de/commandref.html#MQTT_DEVICE).
The definition in FHEM for the subscription of the topic **ebus/global/uptime** looks like this:
```
defmod mqtt.ebusd.global.uptime MQTT_DEVICE
attr mqtt.ebusd.global.uptime IODev Mosquitto
attr mqtt.ebusd.global.uptime event-on-change-reading value
attr mqtt.ebusd.global.uptime room Mosquitto
attr mqtt.ebusd.global.uptime stateFormat value
attr mqtt.ebusd.global.uptime subscribeReading_value ebusd/global/uptime
```