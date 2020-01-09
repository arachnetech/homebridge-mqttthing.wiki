# Tested and Working Configurations
<!-- This is the table of contents, please add a line for your device -->

* Temperature & Humidity Sensor
  * [Sonoff Tasmota Temperature](#Sonoff-Tasmota-Temperature)
  * [Sonoff Tasmota Temperature, Humidity & Air Pressure BME280](#Sonoff-Tasmota-BME280)
  * [Shelly HT Humidity Temperature sensor](#Shelly-HT-Humidity-Temperature-sensor)
  * [Sonoff SC environmental station](#Sonoff-SC-environmental-station)
  * [Philips Hue Motion Sensor](#Philips-Hue-Motion-Sensor)
  * [IKEA TRADFRI Motion Sensor](#IKEA-TRADFRI-Motion-Sensor)
  * [Sonoff Tasmota Temperature and Humidity SI7021](#Sonoff-Tasmota-SI7021)
  * [Sonoff Tasmota Temperature with 2x DS18B20](#Sonoff-Tasmota-2xDS18B20)
  * [Xiaomi Temperature & Humidity sensor](#Xiaomi-temperature--humidity-sensor)
* Carbon Dioxide & Air Quality Sensor
  * [Sonoff Tasmota CO2 & Air Quality CCS881](#Sonoff-Tasmota-CCS881)
* Bulbs
  * [IKEA TRADFRI LED bulb dimmable](#IKEA-TRADFRI-bulb-dimmable)
  * [Philips Hue GO bulb HSV color representation](#Philips-Hue-GO-bulb-HSV-color-representation)
  * [Mirabella Genio LED Blub Dimmable Colour Changing Temp](#Mirabella-Genio-LED-Blub-Dimmable-Colour-Changing-Temp)
  * [OSRAM LIGHTIFY LED Classic B40 tunable white](#OSRAM-LIGHTIFY-LED-Classic-B40-tunable-white)
* Plugs
  * [Innr SmartPlug SP 120](#Innr-SmartPlug-SP-120)
* Bridges
  * [Sonoff RF Bridge 433 - Tasmota upload firmware](#Sonoff-RF-Bridge-433---Tasmota-upload-firmware)  
* Switches
  * [CE Smart Wifi Smart Dimmer](#CE-Smart-Wifi-Smart-Dimmer)
  * [Shelly1 Switch](#Shelly1-Switch)
  * [Sonoff Basic Switch](#Sonoff-basic-switch)
  * [Sonoff Dual Switch](#Sonoff-dual-switch)
  * [Sonoff POW Switch](#Sonoff-pow-switch)
  * [Fibaro Walli Dimmer](#Fibaro-Walli-Dimmer)
  * [Zigbee OnOff Controller](#Zigbee-onoff-controller)
* Contact sensor
  * [Xiaomi Contact sensor](#Xiaomi-contact-sensor)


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

# Sonoff Basic Switch

Example configuration for Sonoff Basic switch, Tasmota firmware and configured topic is "DVES_DFDFE5"  

```
{
        "accessory": "mqttthing",
        "type": "switch",
    	"name": "Oświetlenie kuchnia reflektorki",
	"url": "mqtt://localhost",
	"username": "admin",
	"password": "123456",
        "topics": {
                "setOn": "cmnd/DVES_DFDFE5/power",    
                "getOn": "stat/DVES_DFDFE5/POWER",    
		"getOnline": {
                    "topic": "tele/DVES_DFDFE5/LWT",
                    "apply": "return message == 'Online' ? 'ON' : 'OFF';"
            	    }
            },
            "integerValue": false,
            "onValue": "ON",
            "offValue": "OFF",
            "startPub": {
        	"cmnd/DVES_DFDFE5/power": "",
        	"stat/DVES_DFDFE5/POWER": ""
    		},
            "logMqtt": true
        },

```
Thanks to lulek 2007

# Sonoff Dual Switch

Example configuration for Sonoff Dual Switch, Tasmota firmware and configured topic is "DVES_86D89F"  

```
{
        "accessory": "mqttthing",
        "type": "outlet",
    	"name": "Gniazdo 1 kuchnia",
	"url": "mqtt://localhost",
	"username": "admin",
	"password": "123456",
        "topics": {
                "setOn": "cmnd/DVES_86D89F/power1",    
                "getOn": "stat/DVES_86D89F/POWER1",    
		"getOnline": {
                    "topic": "tele/DVES_86D89F/LWT",
                    "apply": "return message == 'Online' ? 'ON' : 'OFF';"
            	    }
            },
            "integerValue": false,
            "onValue": "ON",
            "offValue": "OFF",
            "startPub": {
        	"cmnd/DVES_86D89F/power1": "",
        	"stat/DVES_86D89F/POWER1": ""
    		},
            "logMqtt": true
        },
        {
        "accessory": "mqttthing",
        "type": "outlet",
    	"name": "Gniazdo 2 kuchnia",
	"url": "mqtt://localhost",
	"username": "admin",
	"password": "123456",
        "topics": {
                "setOn": "cmnd/DVES_86D89F/power2",    
                "getOn": "stat/DVES_86D89F/POWER2",    
		"getOnline": {
                    "topic": "tele/DVES_86D89F/LWT",
                    "apply": "return message == 'Online' ? 'ON' : 'OFF';"
            	    }
            },
            "integerValue": false,
            "onValue": "ON",
            "offValue": "OFF",
            "startPub": {
        	"cmnd/DVES_86D89F/power2": "",
        	"stat/DVES_86D89F/POWER2": ""
    		},
            "logMqtt": true
        },

```
Thanks to lulek 2007

# Sonoff POW Switch

Example configuration for Sonoff POW with Tasmota firmware working with EVE APP

```
        {
            "accessory": "mqttthing",
            "type": "outlet",
            "name": "Main Lights",
            "url": "mqtt://localhost",
            "mqttOptions": {
                "keepalive": 30
            },
            "mqttPubOptions": {
                "retain": true
            },
            "topics": {
                "getOn": "stat/sonoff-0456/POWER",
                "setOn": "cmnd/sonoff-0456/power",
                "getOnline": "tele/sonoff-0456/LWT",
                "getWatts": {
                    "topic": "tele/sonoff-0456/SENSOR",
                    "apply": "return JSON.parse(message).ENERGY.Power;"
                },
                "getVolts": {
                    "topic": "tele/sonoff-0456/SENSOR",
                    "apply": "return JSON.parse(message).ENERGY.Voltage;"
                },
                "getAmperes": {
                    "topic": "tele/sonoff-0456/SENSOR",
                    "apply": "return JSON.parse(message).ENERGY.Current;"
                }
            },
            "history": "true",
            "logMqtt": true,
            "onValue": "ON",
            "offValue": "OFF",
            "onlineValue": "Online",
            "startPub": {
                "cmnd/sonoff-0456/power": ""
            },
            "manufacturer": "ITEAD",
            "model": "Sonoff POW",
            "serialNumber": "XXXXXXXX"
        },
```
Thanks to deon-wentzel

# Sonoff Tasmota Temperature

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

# Sonoff Tasmota BME280

Example configuration for Sonoff-Tasmota with BME280 - Temperature, Humidity & Air Pressure. Edit your in Tasmota configured mqtt topic, my is `wemos-d1-mini-wz`.

```
{
    "accessory": "mqttthing",
    "type": "temperatureSensor",
    "name": "Temperatur BME280",
    "logMqtt": "true",
    "topics":
    {
        "getCurrentTemperature": {
            "topic": "tele/wemos-d1-mini-wz/SENSOR",
            "apply": "return JSON.parse(message).BME280.Temperature;"
        }
    },
    "history": "true"
}
```
```
{
    "accessory": "mqttthing",
    "type": "humiditySensor",
    "name": "Luftfeuchtigkeit BME280",
    "logMqtt": "true",
    "topics":
    {
        "getCurrentRelativeHumidity": {
            "topic": "tele/wemos-d1-mini-wz/SENSOR",
            "apply": "return JSON.parse(message).BME280.Humidity;"
        }
    },
    "history": "true"
}
```
```
{
    "accessory": "mqttthing",
    "type": "airPressureSensor",
    "name": "Luftdruck BME280",
    "logMqtt": "true",
    "topics":
    {
        "getAirPressure": {
            "topic": "tele/wemos-d1-mini-wz/SENSOR",
            "apply": "return JSON.parse(message).BME280.Pressure;"
        }
    },
    "history": "true"
}
```

Thanks to @nicoh88

# Sonoff Tasmota CCS881

Example configuration for Sonoff-Tasmota with CCS881. Edit your in Tasmota configured mqtt topic, my is `wemos-d1-mini-wz`.

# Xiaomi Temperature & Humidity sensor

This is for the Mijia sensor (the round one), but I suspect it'll work for the Aqara as well. You'll need to configure one accessory for temperature and one for humidity.

```
        {
            "accessory": "mqttthing",
            "type": "humiditySensor",
            "name": "Xiaomi humidity sensor",
            "topics": {
                "getCurrentRelativeHumidity": {
                    "topic": "zigbee2mqtt/ID",
                    "apply": "return parseFloat(JSON.parse(message).humidity);"
                },
                "getStatusLowBattery": {
                    "topic": "zigbee2mqtt/ID",
                    "apply": "if (JSON.parse(message).battery < 20) return 1; else return 0;"
                }
            }
        },
        {
            "accessory": "mqttthing",
            "type": "temperatureSensor",
            "name": "Xiaomi temperature sensor",
            "topics": {
                "getCurrentTemperature": {
                    "topic": "zigbee2mqtt/ID",
                    "apply": "return parseFloat(JSON.parse(message).temperature);"
                },
                "getStatusLowBattery": {
                    "topic": "zigbee2mqtt/ID",
                    "apply": "if (JSON.parse(message).battery < 20) return 1; else return 0;"
                }
            }
        }
```

## Carbon Dioxide

```
{
    "accessory": "mqttthing",
    "type": "carbonDioxideSensor",
    "name": "CO2 CCS811",
    "logMqtt": "true",
    "topics":
    {
        "getCarbonDioxideDetected": {
            "topic": "tele/wemos-d1-mini-wz/SENSOR",
            "apply": "return (JSON.parse(message).CCS811.eCO2 <= 1100 ? 'NORMAL' : 'ABNORMAL');"
        },
        "getCarbonDioxideLevel": {
            "topic": "tele/wemos-d1-mini-wz/SENSOR",
            "apply": "return JSON.parse(message).CCS811.eCO2;"
        }
    },
    "carbonDioxideDetectedValues": [ "NORMAL", "ABNORMAL" ]
}
```


## Air Quality Sensor

```
{
    "accessory": "mqttthing",
    "type": "airQualitySensor",
    "name": "Luftqualität CCS811",
    "serviceNames": {
        "temperature": "Temperatur BME280",
        "humidity":    "Luftfeuchtigkeit BME280"
    },
    "logMqtt": "true",
    "topics":
    {
        "getAirQuality": {
            "topic": "tele/wemos-d1-mini-wz/SENSOR",
            "apply": "eco2 = JSON.parse(message).CCS811.eCO2; return (eco2 > 2000 ? 'POOR' : eco2 > 1600 ? 'INFERIOR' : eco2 > 1100 ? 'FAIR' : eco2 > 700 ? 'GOOD' : eco2 <= 700 ? 'EXCELLENT' : 'UNKNOWN');"
        },
        "getAirQualityPPM": {
            "topic": "tele/wemos-d1-mini-wz/SENSOR",
            "apply": "return JSON.parse(message).CCS811.eCO2;"
        },
        "getCurrentTemperature": {
            "topic": "tele/wemos-d1-mini-wz/SENSOR",
            "apply": "return JSON.parse(message).BME280.Temperature;"
        },
        "getCurrentRelativeHumidity": {
            "topic": "tele/wemos-d1-mini-wz/SENSOR",
            "apply": "return JSON.parse(message).BME280.Humidity;"
        },
        "getCarbonDioxideLevel": {
            "topic": "tele/wemos-d1-mini-wz/SENSOR",
            "apply": "return JSON.parse(message).CCS811.eCO2;"
        }
    },
    "airQualityValues": [ "UNKNOWN", "EXCELLENT", "GOOD", "FAIR", "INFERIOR", "POOR" ],
    "history": "true"
}
```

Thanks to @nicoh88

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
    "name": "Humidity",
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

# Sonoff SC environmental station

Sonoff SC environmental station and Tasmota upload firmware https://www.itead.cc/sonoff-sc.html

This station is some difficult to support in mqttthing because light intensity is not in lux, environmental sound level is not supported natively in Home app (but in elegato eve app working), and Air Quality now is not supported.  
but my proposal to temporary workaround. 

```
  {
    "accessory": "mqttthing",
    "type": "temperatureSensor",
    "name": "Temperatura",
    "url": "mqtt://192.168.4.10",
    "username": "admin",
    "password": "12345",
    "caption": "",
    "topics":
    {
        "getCurrentTemperature": {
    	    "topic": "tele/DVES_FD1AFD/SENSOR",
            "apply": "return JSON.parse(message).SonoffSC.Temperature;",
            "logMqtt": false
        }    
    }
    },
    {
    "accessory": "mqttthing",
    "type": "humiditySensor",
    "name": "Wilgotność",
    "url": "mqtt://192.168.4.10",
    "username": "admin",
    "password": "12345",
    "caption": "",
    "topics":
    {
        "getCurrentRelativeHumidity": {
    	    "topic": "tele/DVES_FD1AFD/SENSOR",
            "apply": "return JSON.parse(message).SonoffSC.Humidity;"
        }
    }
    },
    {
    "accessory": "mqttthing",
    "type": "lightSensor",
    "name": "Oświetlenie",
    "url": "mqtt://192.168.4.10",
    "username": "admin",
    "password": "12345",
    "caption": "",
    "topics":
    {
        "getCurrentAmbientLightLevel": {
    	    "topic": "tele/DVES_FD1AFD/SENSOR",
            "apply": "return Math.round( JSON.parse(message).SonoffSC.Light * 100 );"
        }
    }
    },
    {
    "accessory": "mqttthing",
    "type": "speaker",
    "name": "Hałas",
    "url": "mqtt://192.168.4.10",
    "username": "admin",
    "password": "12345",
    "caption": "",
    "topics":
    {
        "getVolume": {
    	    "topic": "tele/DVES_FD1AFD/SENSOR",
            "apply": "return JSON.parse(message).SonoffSC.Noise;"
        }
    }
    },
    {
    "accessory": "mqttthing",
    "type": "humiditySensor",
    "name": "Jakość powietrza",
    "url": "mqtt://192.168.4.10",
    "username": "admin",
    "password": "12345",
    "caption": "",
    "topics":
    {
        "getCurrentRelativeHumidity": {
    	    "topic": "tele/DVES_FD1AFD/SENSOR",
            "apply": "return JSON.parse(message).SonoffSC.AirQuality;"
        }
    }
    },
```
Thanks to lulek2007


# Philips Hue Motion Sensor

Configuration for Philips Hue Motion Sensor - Occupancy, Temperature and Light Intensity Sensor.

The tested configuration uses a javascript function to transform the zigbee2mqtt received message structure into the appropriate get message structure of the homebridge-mqttthing plugin. Philips measured light level is transferred through the formula: 

`Math.pow(10, (measuredValue - 1)/10000) -> lux`

The sensor is connected to an USB Zigbee sniffer (CC2531) and communicate with the mqtt server via [zigbee2mqtt](https://www.zigbee2mqtt.io/).
```
      {
        "accessory": "mqttthing",
        "type": "occupancySensor",
        "name": "PHILIPS Occupancy",
        "topics": {
        "getOccupancyDetected": {
		"topic": "zigbee2mqtt/<deviceID>",
                "apply": "return JSON.parse(message).occupancy;"
             },
        "getBatteryLevel": {
                "topic": "zigbee2mqtt/<deviceID>",
                "apply": "return JSON.parse(message).battery;"
             }  
        }, 
        "integerValue": true,
        "logMqtt": true
      },
      {
        "accessory": "mqttthing",
        "type": "temperatureSensor",
        "name": "PHILIPS Temperature",
        "topics": {
        "getCurrentTemperature": {
                "topic": "zigbee2mqtt/<deviceID>",
                "apply": "return JSON.parse(message).temperature;"
             },
        "getBatteryLevel": {
                "topic": "zigbee2mqtt/<deviceID>",
                "apply": "return JSON.parse(message).battery;"
             }   
        }, 
        "logMqtt": true
      },
      {
        "accessory": "mqttthing",
        "type": "lightSensor",
        "name": "PHILIPS Light Intensity",
        "topics": {
        "getCurrentAmbientLightLevel": {
                "topic": "zigbee2mqtt/<deviceID>",
                "apply": "return Math.pow(10, (JSON.parse(message).illuminance - 1)/10000);"
             } ,
        "getBatteryLevel": {
                "topic": "zigbee2mqtt/<deviceID>",
                "apply": "return JSON.parse(message).battery;"
             }  
        }, 
        "logMqtt": true
      },
```

Replace `<deviceID>` with your paired device ID.

thanks to alexair777

# IKEA TRADFRI Motion Sensor

Configuration for IKEA TRADFRI Motion Sensor - Occupancy.

The sensor is connected to an USB Zigbee sniffer (CC2531) and communicate with the mqtt server via [zigbee2mqtt](https://www.zigbee2mqtt.io/).
```
        {
            "accessory": "mqttthing",
            "type": "occupancySensor",
            "name": "IKEA motion sensor",
            "topics": {
                "getOccupancyDetected": {
                    "topic": "zigbee2mqtt/<deviceID>",
                    "apply": "return JSON.parse(message).occupancy;"
                },
                "getBatteryLevel": {
                    "topic": "zigbee2mqtt/<deviceID>",
                    "apply": "return JSON.parse(message).battery;"
                }
            },
            "integerValue": true,
            "logMqtt": true
        }
```

Replace `<deviceID>` with your paired device ID.

thanks to danielmarcinkowski, based on alexair777's intergration with Philips Hue Motion Sensor

# IKEA TRADFRI bulb dimmable

Configuration for IKEA TRADFRI LED bulbs, tested with:
 - IKEA TRADFRI LED bulb E12/E14/E17 400 lumen, dimmable warm white, chandelier opal
 - IKEA TRADFRI LED bulb E27 1000 lumen, dimmable, opal white

The bulbs were connected to an USB Zigbee sniffer (CC2531) and communicate with the mqtt server via [zigbee2mqtt](https://www.zigbee2mqtt.io/).
```
{
			"accessory": "mqttthing",
			"type": "lightbulb",
			"name": "Wohnzimer-Stehlampe",
			"onValue": "ON",
			"offValue": "OFF",
			"topics": {
				"getOn": {
					"topic": "zigbee2mqtt/0x000d6ffffed3dd42",
					"apply": "return JSON.parse(message).state"
				}, 
				"setOn": "zigbee2mqtt/0x000d6ffffed3dd42/set",
				"getBrightness": {
					"topic": "zigbee2mqtt/0x000d6ffffed3dd42",
					"apply": "return Math.round(JSON.parse(message).brightness / 2.55)"
				}, 
				"setBrightness": {
					"topic": "zigbee2mqtt/0x000d6ffffed3dd42/set",
					"apply": "return JSON.stringify({brightness: Math.round(message * 2.55)})"
				}
			}
		}
```
Thanks to dylexrocks

# Philips Hue GO bulb HSV color representation

Configuration for Philips Hue GO bulb. 

The tested configuration uses a javascript conversion to transform the HSV output structure [hue, saturation, brightness] of the homebridge-mqttthing plugin into the appropriate zigbee2mqtt message structure.
(http://www.zigbee2mqtt.io/information/mqtt_topics_and_message_structure.html)

The bulb is connected to an USB Zigbee sniffer (CC2531) and communicate with the mqtt server via [zigbee2mqtt](https://www.zigbee2mqtt.io/).
```
      {
        "accessory": "mqttthing",
        "type": "lightbulb",
        "name": "HUE Go",
        "onValue": "ON",
        "offValue": "OFF",
        "topics": {
        "getOn": {
                "topic": "zigbee2mqtt/<deviceID>",
                "apply": "return JSON.parse(message).state"
        }, 
        "setOn": "zigbee2mqtt/<deviceID>/set", 
        "setHSV": {
                "topic": "zigbee2mqtt/<deviceID>/set",
                "apply": "return JSON.stringify({transition: 2, brightness: Math.round(message.substr(message.lastIndexOf(',')+1,message.length)* 2.55), color: {hue: message.substr(0,message.indexOf(',')), saturation: message.substr(message.indexOf(',')+1,(message.lastIndexOf(',')-message.indexOf(','))-1)}})"
        }
      }
      },
```

Replace `<deviceID>` with your paired device ID.

thanks to alexair777

# Mirabella Genio LED Blub Dimmable Colour Changing Temp
Configuration for Mirabella Genio Colour Changing LED Bulb.
Flashed with Tasmota and loaded with the following template:
```
{"NAME":"GenioBulbWCD","GPIO":[0,0,0,0,37,40,0,0,38,41,39,0,0],"FLAG":0,"BASE":18}
```
```
{
		"accessory": "mqttthing",
		"type": "lightbulb",
		"name": "LEDLight",
		"url": "mqtt://mqttbroker",
		"username": "DVES_USER",
		"password": "123456",
		"topics": {
			"setOn": "cmnd/DVES_8FC32E_fb/power",
			"getOn": "stat/DVES_8FC32E_fb/POWER",
			"getOnline": {
				"topic": "tele/sonoff/LWT",
				"apply": "return message == 'Online' ? 'ON' : 'OFF';"
			},"getBrightness": "nodered/DVES_8FC32E_fb/dimmer/get",
        "setBrightness": "cmnd/DVES_8FC32E_fb/Dimmer",
        "getColorTemperature": "nodered/DVES_8FC32E_fb/colortemp/get",
        "setColorTemperature": "cmnd/DVES_8FC32E_fb/CT"
		},
		"integerValue": false,
		"onValue": "ON",
		"offValue": "OFF",
		"startPub": {
			"cmnd/DVES_8FC32E_fb/power": "",
			"stat/DVES_8FC32E_fb/POWER": ""
		},
		"logMqtt": true
	}
```
Thanks Jamie Collins

# OSRAM LIGHTIFY LED Classic B40 tunable white
Configuration for OSRAM LIGHTIFY LED Classic B40 tunable white.

The bulbs were connected to an USB Zigbee sniffer (CC2531) and communicate with the mqtt server via [zigbee2mqtt](https://www.zigbee2mqtt.io/).

```
{
            "accessory": "mqttthing",
            "type": "lightbulb",
            "name": "Schlafzimmer-links",
            "topics": {
                "getOn": {
                    "topic": "zigbee2mqtt/bulb/ct/0x7cb03eaa00ae1fd7",
                    "apply": "return JSON.parse(message).state;"
                },
                "setOn": "zigbee2mqtt/bulb/ct/0x7cb03eaa00ae1fd7/set",
                "getBrightness": {
                    "topic": "zigbee2mqtt/bulb/ct/0x7cb03eaa00ae1fd7",
                    "apply": "return Math.round(JSON.parse(message).brightness / 2.54)"
                },
                "setBrightness": {
                    "topic": "zigbee2mqtt/bulb/ct/0x7cb03eaa00ae1fd7/set",
                    "apply": "return JSON.stringify({brightness: Math.round(message * 2.54)})"
                },
                "getColorTemperature": {
                    "topic": "zigbee2mqtt/bulb/ct/0x7cb03eaa00ae1fd7",
                    "apply": "return Math.round(140 + (JSON.parse(message).color_temp - 153) * 360 / 217)"
                },
                "setColorTemperature": {
                    "topic": "zigbee2mqtt/bulb/ct/0x7cb03eaa00ae1fd7/set",
                    "apply": "return JSON.stringify({color_temp: Math.round(153 + (message - 140) * 217 / 360)})"
                }
            },
            "onValue": "ON",
            "offValue": "OFF"
        }
```
Thanks to dylexrocks

# Innr SmartPlug SP 120

Configuration for Innr SmartPlug SP 120. Tested with zigbee2mqtt as bridge.

```
{
            "accessory": "mqttthing",
            "type": "outlet",
            "name": "Lichterkette",
            "topics": {
                "getOn": {
                    "topic": "zigbee2mqtt/ID",
                    "apply": "return JSON.parse(message).state"
                },
                "setOn": "zigbee2mqtt/ID/set",
                "getInUse": {
                    "topic": "zigbee2mqtt/ID",
                    "apply": "return JSON.parse(message).state"
                },
                "getWatts": {
                    "topic": "zigbee2mqtt/ID",
                    "apply": "return JSON.parse(message).power"
                },
                "getVolts": {
                    "topic": "zigbee2mqtt/ID",
                    "apply": "return JSON.parse(message).voltage"
                },
                "getAmperes": {
                    "topic": "zigbee2mqtt/ID",
                    "apply": "return JSON.parse(message).current"
                }
            },
            "onValue": "ON",
            "offValue": "OFF",
            "history": "true"
        }
```

This configuration sets the "outlet in use" property to true, if the outlet is on and to false if the outlet is off. To set the "outlet in use" property based on energy consumption, replace `getInUse` in the configuration with the following value. This snipped sets "outlet in use" to true if the energy consumption is greater then 10 Watt. You can replace the "10" with your own value.

```
"getInUse": {
    "topic": "zigbee2mqtt/ID",
    "apply": "return (JSON.parse(message).power > 10) ? 'ON' : 'OFF'"
},
```

# Sonoff RF Bridge 433 - Tasmota upload firmware 

Configuration for Sonoff RF Bridge 433 and  Tasmota firmware https://www.itead.cc/wiki/Sonoff_RF_Bridge_433 and more specifically for very chip accessors cooperating with the bridge:


**SECURI D026**, the smallest overall sensor I have found  https://pl.aliexpress.com/item/Door-Window-Sensor-House-Alarm-433mhz-G90b-Home-Security-Burglar-Sensor-PIR-Door-Magnetic-Wireless-Alarm/32888865480.html?spm=a2g17.10010108.1000016.1.42b06346xpZ08y&isOrigTitle=true 
two state (open/close) sensor, low battery and tempered info: 


```
{
    "accessory": "mqttthing",
    "type": "contactSensor",
    "name": "Sensor_1",
    "url": "mqtt://192.168.4.10",
    "username": "admin",
    "password": "12345",
    "caption": "",
    "topics":
    {
        "getContactSensorState": {
    	    "topic": "tele/DVES_B2AE5C/RESULT",
            "apply": "return( ( JSON.parse(message).RfReceived.Data == 'open_code' ) ? 1 : null || ( JSON.parse(message).RfReceived.Data == 'close_code' ) ? 0  : null);"
            },
"getStatusTampered": {
    	    "topic": "tele/DVES_B2AE5C/RESULT",
            "apply": "return( ( JSON.parse(message).RfReceived.Data == 'tempered_code' ) ? 1 : null );"
    	    },
        "getStatusLowBattery": {
    	    "topic": "tele/DVES_B2AE5C/RESULT",
            "apply": "return( ( JSON.parse(message).RfReceived.Data == 'battery_low_code' ) ? 1 : null );"
    	    }
    },
	    "integerValue": true,
            "logMqtt": false
    },  
```

i.e. the open_code, close_code,  is catch from sonoff rf 433 Tasmota firmware console who look like  

```
22:53:50 MQT: tele/DVES_B2AE5C/RESULT = {"RfReceived":{"Sync":9540,"Low":340,"High":910,"Data":"7CF1EE","RfKey":"None"}}
22:53:55 MQT: tele/DVES_B2AE5C/RESULT = {"RfReceived":{"Sync":9430,"Low":310,"High":940,"Data":"7CF1E7","RfKey":"None"}}
```  
open is 7CF1EE and close 7CF1E7 and DVES_B2AE5C is topic name set in bridge

**DIGOO DG-HOSA HOSA 433 mhz**  https://www.aliexpress.com/i/32828235142.html leak detection sensor, open code is triggered after circuit short by water a close state is generated by button on sensor case  (after break leak water :) ) 

configuration is similar to above but change sensor type
```
"type": "leakSensor",
"getLeakDetected":
```
**DIGOO DG-HOSA HOSA** https://pl.aliexpress.com/item/DIGOO-DG-HOSA-Wireless-Infrared-PIR-Detector-Sensor-For-433MHz-Home-Security-Alarm-System-Kits/32819986075.html

like above but change sensor type and off after period time (this is one state sensor)
```
"type": "motionSensor",
"getMotionDetected":{
    	    "topic": "tele/DVES_B2AE5C/RESULT",
            "apply": "return( ( JSON.parse(message).RfReceived.Data == 'trigger_code' ) ? 1 : null);"
    	    }

"turnOffAfterms": "6000",
```
Notice: I've provided links to products not for advertising, but the things I bought are cheap and work reliably in my home

Thanks to lulek2007

# Fibaro Walli Dimmer

* Z-Wave model FGWDEU-111
* tested with Open-ZWave version 1.6-880, open-zwave-mqtt 2.02, homebridge-mqttthing 1.0.45
* replace occurrences of "node6" with your own Z-Wave node number



        {
            "accessory": "mqttthing",
            "type": "lightbulb",
            "name": "Strahler",
            "topics": {
                "getOn": {
                    "topic": "node6/switch_multilevel/1/target_value",
                    "apply": "return message > 0 ? '255' : '0';"
                },
                "setOn": "node6/switch_multilevel/1/level/set",
                "setBrightness": {
                    "topic": "node6/switch_multilevel/1/level/set",
                    "apply": "return message == '100' ? '255' : message;"
                },
                "getBrightness": "node6/switch_multilevel/1/target_value"
            },
            "onValue": "255",
            "offValue": "0"
        }
 
# Sonoff Tasmota SI7021

Example configuration for Sonoff-Tasmota with SI7021 - Temperature and Humidity. Edit your in Tasmota configured mqtt topic, my is `Sonoff Basic with Tasmota`.

```
        {
            "accessory": "mqttthing",
       	    "type": "temperatureSensor",
            "name": "TEST-TEMP-EXT",
            "url": "mqtt://Your IP address server",
            "username": "",
            "password": "",
            "topic": "tele/Spot_Erable/SENSOR",
            "caption": "",
            "sensorPropertyName": "SI7021",
            "topics": {
                "getCurrentTemperature": {
                    "topic": "tele/Spot_Erable/SENSOR",
                	"apply": "return JSON.parse(message)[\"SI7021\"].Temperature;"  
                		},
                "getStatusFault": "",
                "getStatusTampered": "",
                "getStatusLowBattery": ""
            		},
            "history": ""
        }
```
```
        {
            "accessory": "mqttthing",
            "type": "humiditySensor",
            "name": "TEST-Humidity_EXT",
            "url": "mqtt://Your IP address server",
            "username": "",
            "password": "",
            "topic": "tele/Spot_Erable/SENSOR",
            "caption": "",
            "sensorPropertyName": "SI7021",
            "topics": {
                "getCurrentRelativeHumidity": {
                    "topic": "tele/Spot_Erable/SENSOR",
                	"apply": "return JSON.parse(message)[\"SI7021\"].Humidity;"  
                		},
                "getStatusFault": "",
                "getStatusTampered": "",
                "getStatusLowBattery": ""
            		},
            "history": ""
        }
```

# Sonoff Tasmota 2xDS18B20

Example configuration for Sonoff TH16 with Tasmota firmware and two DS18B20 Temperature.

```
        {
        	"accessory": "mqttthing",
       	 	"type": "temperatureSensor",
        	"name": "TEST-THP-IN",
        	"url": "Your IP address server",
       	 	"username": "username",
        	"password": "password",
        	"topics": {
            	"getCurrentTemperature": {
                	"topic": "tele/thermopompe/SENSOR",
                	"apply": "return JSON.parse(message)[\"DS18B20-1\"].Temperature;"                	
            			}
       			 	}
    	},             
        {
        	"accessory": "mqttthing",
       	 	"type": "temperatureSensor",
        	"name": "TEST-THP-OUT",
        	"url": "Your IP address server",
       	 	"username": "username",
        	"password": "password",
        	"topics": {
            	"getCurrentTemperature": {
                	"topic": "tele/thermopompe/SENSOR",
                	"apply": "return JSON.parse(message)[\"DS18B20-2\"].Temperature;"            	
            			}
       				 }
    	},     

```

# Zigbee OnOff Controller

Example configuration for the Zigbee OnOff Controller (In/Out: AC 85–265V, Maxload: 250V/10A).

```
        {
            "accessory": "mqttthing",
            "type": "switch",
            "name": "OnOffController",
            "onValue": "ON",
            "offValue": "OFF",
            "topics": {
                "getOn": {
                    "topic": "zigbee2mqtt/ID",
                    "apply": "return JSON.parse(message).state"
                },
                "setOn": "zigbee2mqtt/ID/set"
            }
        },
```

# Xiaomi Contact sensor

This is for the original version (Mijia), but it will probably work with the Aqara version as well.

```
        {
            "accessory": "mqttthing",
            "type": "contactSensor",
            "history": true,
            "name": "Door sensor",
            "topics": {
                "getContactSensorState": {
                    "topic": "zigbee2mqtt/ID",
                    "apply": "return !(JSON.parse(message).contact);"
                },
                "getStatusLowBattery": {
                    "topic": "zigbee2mqtt/ID",
                    "apply": "if (JSON.parse(message).battery < 20) return 1; else return 0;"
                },
                "getBatteryLevel": {
                    "topic": "zigbee2mqtt/ID",
                    "apply": "return JSON.parse(message).battery;"
                }
            },
            "integerValue": true
        }
```
<!-- Please add your device configurations above here -->