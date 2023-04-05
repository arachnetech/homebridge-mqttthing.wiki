{
    "type": "switch",
    "name": "Relay 1",
    "url": "mqtt://192.168.1.88:1883",
    "username": "gone",
    "password": "1234",
    "logMqtt": true,
    "topics": {
        "setOn": "KC868_A32/B48A0A40454C/SET"
    },
    "onValue": "{\"output1\":{\"value\":true}}\" }",
    "offValue": "{\"output1\":{\"value\":false}}\" }",
    "manufacturer": "Kincony",
    "model": "KC868-A32",
    "serialNumber": "B48A0A40454C",
    "firmwareRevision": "v1.0.10",
    "_bridge": {
        "username": "0E:EC:E7:17:46:33",
        "port": 59618
    },
    "accessory": "mqttthing"
}