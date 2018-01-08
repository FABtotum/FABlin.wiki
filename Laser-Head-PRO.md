Hardware
========

I/O
---

|  #  | FABlin pin     | Function |  dir   | HDB pin | Application |
| --: | -------------- | -------- | :----: | ------- | ----------- |
|  10 | `HEATER_0_PIN` | GPIO     | &rArr; | *HEAT +*  | Power       |
|  11 | `SERVO0_PIN`   | PWM      | &rarr; | *SERVO PWM* | Laser lvl |
| A13 | `TEMP_0_PIN`   | ADC      | &larr; | *THERM +* | Temperature |
|   9 | `FAN_PIN`      | PWM      | &rArr; | *BLOWER*  | Aspiration fan |
|  23 | `NOT_SERVO1_ON_PIN` | GPIO | &rArr; | *SERVO +5V* | Pointer  |
|  21 | `I2C_SCL`      | GPIO     | &larr; | *I2C SCL* | Probe       |


Firmware
========

Configuration
-------------

| property | value |
| -------- | ----- |
| Working Mode | `2` (Laser) |
| Head ID  | `7`   |

### Minimal initialization

    M793 S0  ; Disable head
    M450 S2  ; Set 'Laser' working mode
    M793 S7  ; Install 'Laser PRO' head


### Full Initialization sequence
*tested with FABlin version 1.1.1 up* **recommended**

    M793 S0  ; Disable head
    M450 S2  ; Set 'Laser' working mode
    M793 S7  ; Install 'Laser PRO' head
    M718     ; Enable 24vdc on HEAT + line
    M563 P0 D0 H5 S0 ; Enable 1st extruder (4th axis), head temp. sensor; disable head serial lines


G-code
------

| g-code | notes |
| ------ | ----- |
| `M60 S<power>` | Set laser power immediately |
| `M61 S<power>` | Wait and set laser power    |
| `M62`     | Turn off laser |
| `M718`    | Power laser head |
| `M719`    | Unpower laser head |
| `M746 S2` | Enable head probe  |
| `M746 S0` | Disable head probe |
| `G38`     | Probe a point with the head probe |


