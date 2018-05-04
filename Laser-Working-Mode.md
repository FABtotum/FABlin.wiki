Servo
-----

### Servo 0
The servo 0 driver is detached. Head servo motor lines are reserved for controlling a laser module. They are controlled with a set of [dedicated commands](#g-code) rather than the usual CNC-mode milling commands.

Temperature
-----------

### Heaters
Both head and bed heaters are disabled in this mode

### Sensors
Whereas head and bed temperature sensor are enabled:

- **sensor 0** (Bed) bed temp sensor is enabled to sense the correct orientation of the build platform
- **sensor 1** (Head) head sensor is enabled to watch max temp of the laser module

G-code
------

| Command | Description |
| ------- | ----------- |
|`M60 S<0-255>`| [Set laser power immediately](http://fabtotum.github.io/FABlin/#File:Marlin_main.cpp:M60)     |
|`M61 S<0-255>`| [Finish moves and set laser power](http://fabtotum.github.io/FABlin/#File:Marlin_main.cpp:M61)|
|`M62    `     | [Turn off laser](http://fabtotum.github.io/FABlin/#File:Marlin_main.cpp:M62)                  |
|`M852 S<0-...>`| [Set laser security timeout](http://fabtotum.github.io/FABlin/#File:Marlin_main.cpp:M852)    |
