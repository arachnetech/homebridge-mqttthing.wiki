`{
        "accessory": "mqttthing",
        "type": "motionSensor",
        "name": "Doorbell",
        "url": "mqtt://YOUR_MQTT_SERVER_IP_ADDRESS_HERE",
        "username": "",
        "password": "",
        "caption": "",
        "topics":
        {
            "getMotionDetected":   {
              "topic": "tele/YOUR_MQTT_SONOFF_BRIDGE_NAME_HERE/RESULT",
          "apply": "return( ( JSON.parse(message).RfReceived.Data == 'YOUR_RF_CODE_HERE' ) ? 1 : 0);"
              }
        },
        "integerValue": true,
        "turnOffAfterms": "6000"
    },`