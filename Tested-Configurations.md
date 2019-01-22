# Tested and Working Configurations
<!-- This is the table of contents, please add a line for your device -->

* Bulbs
* Plugs
* Switches
  * [CE Smart Wifi Smart Dimmer](#-CE-Smart-Wifi-Smart-Dimmer)


<!-- Please add your device configurations here -->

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