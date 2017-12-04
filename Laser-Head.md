This page describes the hardware requirmements and FABlin settings for the *FABtotum Laser Head*. You can reference to them in troubleshooting and developing new custom heads with similar behavior.


Hardware
========

IO
---

|  #  | FABlin pin     | func |  dir   | HDB pin     | Application       |
| --: |--------------- | ---- | :----: | ----------- | ----------------- |
| `10` | `HEATER_0_PIN` | GPIO | &rArr; | *HEAT +*    | **Power supply**  |
| `11` | `SERVO0_PIN`   | PWM  | &rarr; | *SERVO PWM* | **Laser intensity** |
| `13` | `TEMP_0_PIN`   | ADC  | &larr; | *THERM +*   | **Temp. measure** |

