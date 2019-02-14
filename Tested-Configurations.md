# Tested and Working Configurations
<!-- This is the table of contents, please add a line for your device -->

* Temperature & Humidity Sensor
  * [Sonoff Tasmota Tmeperature](#Sonoff-Tasmota-Tmeperature)
  * [Shelly HT Humidity Temperature sensor](#-Shelly-HT-Humidity-Temperature-sensor)
* Bulbs
* Plugs
* Switches
  * [CE Smart Wifi Smart Dimmer](#-CE-Smart-Wifi-Smart-Dimmer)
  * [Shelly1 Switch](#-Shelly1-Switch)


<!-- Please add your device configurations below here -->

# Shelly1 Switch

This is an example configuration of the Shelly1 switch https://shelly-api-docs.shelly.cloud/#shelly1

Insert the name of your device in place "shelly1-259DD6"


      {
      "accessory": "mqttthing",
      "type": "switch",
      "name": "LED lamp",
      "topics":
      {
       "getOn":"shellies/shelly1-259DD6/relay/0",
       "setOn":"shellies/shelly1-259DD6/relay/0/command",
       "getOnline":"shellies/shelly1-259DD6/online" 
      },
       "onValue": "on",
       "offValue": "off",
       "onlineValue": "true",
       "logMqtt": true
    },

Thanks to lulek2007

# CE Smart Wifi Smart Dimmer

This are the settings using my CE Smart Wifi Dimmer model WF-500D. I replaced the stock Tuya firmware with Sonoff-Tasmota following the instructions here.  https://github.com/SynAckFin/TuyOTA/wiki/Walkthrough

Once I had my device configured, I set the full topic to include the device name as part of the topic, ie `%prefix%/%topic%-0685/`.

```
{
    "accessory": "mqttthing",
    "type": "lightbulb",
    "name": "Beside Stairs",
    "topics":
    {
        "getOn":                "stat/sonoff-0685/POWER",
        "setOn":                "cmnd/sonoff-0685/power",
        "getBrightness": {
                "topic":        "stat/sonoff-0685/RESULT",
                "apply":        "return JSON.parse(message).Dimmer;"
                },
        "setBrightness":        "cmnd/sonoff-0685/dimmer"
    },
   "onValue": "ON",
   "offValue": "OFF",
   "startPub": {
            "cmnd/sonoff-0685/dimmer": "",
            "cmnd/sonoff-0685/power": ""
        }
}
```

Thanks to NorthernMan54

# Sonoff Tasmota Tmeperature

Example configuration for most Sonoffs with Tasmota firmware.

        {
            "accessory": "mqttthing",
            "type": "temperatureSensor",
            "name": "YourName",
            "url": "mqtt://broker's IP",
            "username": "username",
            "password": "password",
            "topics": {
                "getCurrentTemperature": {
                    "topic": "tele/YourName/SENSOR",
                    "apply": "return JSON.parse(message).DS18B20.Temperature;"
                }
            }
        }

Thanks to bartoszwas

# Shelly HT Humidity Temperature sensor

example of a shelly HT configuration https://shelly-api-docs.shelly.cloud/#shelly-h-amp-t

Insert the name of your device in place "shellyht-22C5C7"
```
 {
    "accessory": "mqttthing",
    "type": "temperatureSensor",
    "name": "Temperature",
    "url": "mqtt://192.168.4.10",
    "username": "admin",
    "password": "12345",
    "caption": "",
    "topics":
    {
        "getCurrentTemperature": "shellies/shellyht-22C5C7/sensor/temperature",
	"getOnline": "shellies/shellyht-22C5C7/online",
        "getBatteryLevel": "shellies/shellyht-22C5C7/sensor/battery",
        "getChargingState": ""
    },
            "logMqtt": false
    },
    {
    "accessory": "mqttthing",
    "type": "humiditySensor",
    "name": "WHumidity",
    "url": "mqtt://192.168.4.10",
    "username": "admin",
    "password": "12345",
    "caption": "",
    "topics":
    {
        "getCurrentRelativeHumidity": "shellies/shellyht-22C5C7/sensor/humidity",
	"getOnline": "shellies/shellyht-22C5C7/online",
        "getBatteryLevel": "shellies/shellyht-22C5C7/sensor/battery",
        "getChargingState": ""
    },
                "logMqtt": false
    }
```
because the sensor sends data to the broker MQTT within a set time or after changing the temperature or humidity, (shell HT is powered by battery and periodically online) set MQTT on shelly HT:

check Clean Session and Retain, 
Max QoS 1

Will Topic: shellies/shellyht-22C5C7/online
Will Message: true

and in MQTT broker like mosquito in mosquito.conf
```
autosave_interval 1800
autosave_on_changes false
persistence true
persistence_file mosquitto.db
persistence_location /mosquitto/data/path/ etc.

```
Thanks to lulek2007
  
<!-- Please add your device configurations above here -->