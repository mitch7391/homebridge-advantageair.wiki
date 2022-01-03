<p align="center">
  <a href="https://github.com/homebridge/homebridge"><img src="https://user-images.githubusercontent.com/3979615/78117996-11067e80-7452-11ea-98e9-62b5f46a1ab5.png" width="250"></a>
</p>

# Introduction
This guide provides a demonstration of all of the options available for **homebridge-cmd4-AdvantageAir** and how to build your `config.json`. You may or may not be aware but homebridge-cmd4-AdvantageAir is not its own independent plugin and requires [homebridge-cmd4](https://github.com/ztalbot2000/homebridge-cmd4) to operate. This 'pseudo-plugin' only provides you with the bash script and a delivery method for me to keep your script up to date with the latest features. This will mean that when it comes to creating your `config.json`; you will actually be editing the config for **homebridge-cmd4**.

# Config Options
## Platform Directives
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
You may or may not already have other accessories or platforms defined already. From here we would begin to set out the homebridge-cmd4 platform directives.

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

At this stage we have not yet defined any accessories inside of the homebridge-cmd4 platform. Here is a short description of each of the platform's directives:

* `"platform"`: **Must always be set to `"Cmd4"`.**
* `"name"`: **Must always be set to `"Cmd4"`.**
* `"outputConstants"`: Tells homebridge-cmd4 to send strings "TRUE"/"FALSE" instead of 0/1 for all accessories. **Must always be set to `false`.**
* `"statusMsg"`: Tells homebridge-cmd4 to log 'Set Status Message' for all Accessories. **Optional, set to `true` or `false`.**
* `"timeout"`: Tells homebridge-cmd4 how long to wait before killing the state command of all polled characteristics. **Adjustable, set to `5000`.**
* `"stateChangeResponseTime"`: Tells homebridge-cmd4 how long to wait between a Set and Get command. **Must always be set to `0`.**
* `"constants"`: An area to define constants in one place to be used throughout multiple accessories. In this case the IP Address of our Advantage Air system.
  * `"key"`: The key or constant to be used throughout the config. **Must always be set to `"${IP}"`.**
  * `"value"`: The value set for your key or constant. **Must always be set to the IP Address of your Advantage Air System.**
* `"queueTypes"`: Please read more [here](https://github.com/ztalbot2000/homebridge-cmd4/blob/master/docs/Developers.md#priority-queued-polling) if you want a full description on Priority Queuing.
  * `"queue"`: Much like `"key"`, this is the name of the particular queue you are setting. I have named mine queue `A` and have other queues defined for other projects that use homebridge-cmd4.      
   * `"queueType"`: Due to the read/write limitations of the Advantage Air control units; we have to use WoRm (Write once Read Many) priority queued polling. **Must always be set to `"WoRm"`.**

Now that we have defined the platform directives, we are ready to start adding accessories for Advantage Air.


## Zone Control
### Switches
### Lightbulbs

## Temperature Sensors
Your system may come with Temperature sensors for some or all of your zones.

## Fan

## Thermostat

## Advanced Options