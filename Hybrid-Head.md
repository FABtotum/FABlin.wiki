Hardware
========

IO
---

| pin | FABlin pin        | func |  dir   | HDB pin     | Application       |
| --: | ----------------- | ---- | :----: | ----------- | ----------------- |
|`  9`|`FAN_PIN`          | sPWM | &rArr; | _BLOWER +_  | **Fan power**     |
|` 10`|`HEATER_0_PIN`     | GPIO | &rArr; | _HEAT +_    | **Heater power**  |
|` 11`|`SERVO0_PIN`       | sPWM | &rarr; | _SERVO PWM_ | **Mill motor speed ctl.** |
|` 13`|`TEMP_0_PIN`       | ADC  | &larr; | _THERM +_   | **Temp. measure** |
|` 20`|`I2C_SDA`          | I2C  | &harr; | _I2C SDA_   | **I²C data**      |
|` 21`|`I2C_SCL`          | I2C  | &harr; | _I2C SCL_   | **I²C clock**     |
|` 23`|`NOT_SERVO1_ON_PIN`| GPIO | &rArr; | _SERVO +5V_ | **Mill motor enable**  |
|` 41`|`MILL_MOTOR_ON_PIN`| GPIO | &rArr; | _24VDC_     | **Mill motor power** |


Software
========

Configuration
-------------

Working mode: `M450 S0`

Head ID: `M793 S1`