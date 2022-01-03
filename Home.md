<p align="center">
  <a href="https://github.com/homebridge/homebridge"><img src="https://user-images.githubusercontent.com/3979615/78117996-11067e80-7452-11ea-98e9-62b5f46a1ab5.png" width="250"></a>
</p>

# Introduction
This guide provides a demonstration of all of the options available for **homebridge-cmd4-AdvantageAir** and how to build your `config.json`. You may or may not be aware but homebridge-cmd4-AdvantageAir is not its own independent plugin and requires **homebridge-cmd4** to operate. This 'pseudo-plugin' only provides you with the bash script and a delivery method for me to keep your script up to date with the latest features. This will mean that when it comes to creating your `config.json`; you will actually be editing the config for **homebridge-cmd4**.

# Config Options
## Platform Constants
We will start start out with the very basics of a Homebridge `config.json`.

```json
{
    "bridge": {
        "name": "Homebridge",
        "username": "CC:22:3D:E3:CE:30",
        "port": 51826,
        "pin": "123-45-678"
    },
    "accessories": [
        {
        }
    ],
    "platforms": [
        {
        }
    ]
}
```
You may or may not already have other accessories or platforms defined already. From here we would begin to set out the homebridge-cmd4 platform constants.

```json
{
    "bridge": {
        "name": "Homebridge",
        "username": "CC:22:3D:E3:CE:30",
        "port": 51826,
        "pin": "123-45-678"
    },
    "accessories": [
        {
        }
    ],
    "platforms": [
        {
            "platform": "Cmd4",
            "name": "Cmd4",
            "outputConstants": false,
            "statusMsg": true,
            "timeout": 5000,
            "stateChangeResponseTime": 0,
            "constants": [
                {
                    "key": "${IP}",
                    "value": "192.168.0.173"
                }
            ],
            "queueTypes": [
                {
                    "queue": "A",
                    "queueType": "WoRm"
                }
            ],
            "accessories": [
                {
                }
            ]
        }
    ]
}
```
At this stage we have not yet defined any accessories inside of the homebridge-cmd4 platform.


## Zone Control
### Switches
### Lightbulbs

## Temperature Sensors
Your system may come with Temperature sensors for some or all of your zones.

## Fan

## Thermostat

## Advanced Options