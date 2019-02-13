# Tested and Working Configurations
<!-- This is the table of contents, please add a line for your device -->

* Temperature Sensor
  * [Sonoff Tasmota Tmeperature](#Sonoff-Tasmota-Tmeperature)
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

Example configuration for most Sonoff with Tasmota firmware.

        {
            "accessory": "mqttthing",
            "type": "temperatureSensor",
            "name": "YourName",
            "url": "mqtt://192.168.88.10",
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
<!-- Please add your device configurations above here -->