Hardware
========

I/O
---

|  #  | FABlin pin   | func |  dir   | HDB pin   | Application    |
| --: | ------------ | ---- | :----: | --------- | -------------- |
|` 10`|`HEATER_0_PIN`| GPIO | &rArr; |_HEAT +_   | Power          |
|` 11`|`SERVO0_PIN`  | PWM  | &rarr; |_SERVO PWM_| Laser lvl      |
|`A13`|`TEMP_0_PIN`  | ADC  | &larr; |_THERM +_  | Temperature    |
|`  9`|`FAN_PIN`     | PWM  | &rArr; |_BLOWER_   | Aspiration fan |
|` 23`|`NOT_SERVO1_ON_PIN`| GPIO | &rArr; |_SERVO +5V_| Pointer   |
|` 21`|`I2C_SCL`     | GPIO | &larr; |_I2C SCL_  | Probe          |


Firmware
========

Configuration
-------------

### Base setup
| property | value |
| -------- | ----- |
| Working Mode | `2` (Laser) |
| Head ID  | `7`   |

### Hardcoded configuration
``` C++
tools.factory[FAB_HEADS_laser_pro_ID].mode = WORKING_MODE_LASER;  // M450 S2
tools.factory[FAB_HEADS_laser_pro_ID].extruders= 1;                           // M563 D0
tools.factory[FAB_HEADS_laser_pro_ID].heaters = TP_SENSOR_0 | TP_SENSOR_BED;  //      H4:5
tools.factory[FAB_HEADS_laser_pro_ID].thtable =  3;  // M800 S3
tools.factory[FAB_HEADS_laser_pro_ID].mintemp = 10;  // M801 R10
tools.factory[FAB_HEADS_laser_pro_ID].maxtemp = 80;  //      S80
```

### Additional configuration
``` C++
tools.factory[FAB_HEADS_laser_pro_ID].mods = "M720 H1\n";
```

| Command | Description |
| ------- | ----------- |
|`M720 H1`| Enable _HEAD +_ power line |

G-code
------

| Command | Description |
| ------- | ----------- |
|`M60 S<0-255>`| [Set laser power immediately](http://fabtotum.github.io/FABlin/#File:Marlin_main.cpp:M60)     |
|`M61 S<0-255>`| [Finish moves and set laser power](http://fabtotum.github.io/FABlin/#File:Marlin_main.cpp:M61)|
|`M62    `     | [Turn off laser](http://fabtotum.github.io/FABlin/#File:Marlin_main.cpp:M62)                  |
|`M852 S<0-...>`| [Set laser security timeout](http://fabtotum.github.io/FABlin/#File:Marlin_main.cpp:M852)    |
|`M746 S2`| Enable head probe                 |
|`M746 S0`| Disable head probe                |
|`G38    `| Probe a point with the head probe |


