
To do any worthwhile testing having your sensor connected first is 
imperative.
In this example we'll be using the MPU9250 sensor and we'll connect it to the BeagleBone Black using the SPI0 interface.

The table shows which pins should be connected on the BeagleBone Black and the MPU9250:


| BeagleBone           | MPU9250      | 
| -------------------- |:------------:|
| P9\_1 (GND)          | GND          |
| P9\_3  (3.3V)        | VCC          |
| P9\_17 (SPI0\_CS0)   | NCS          |
| P9\_18 (SPI0\_D1)    | SDA / SDI    |
| P9\_21 (SPI0\_D2)    | AD0 / SD0    |
| P9\_22 (SPI0\_SCLK)  | SCL / SCLK   |

P9 here signifies the array of pins on the side closer to the 5V 
connector on the BeagleBone Black.

When connected, your cables should look something like this:

![GIMP takes a long time](images/BBB_SPI0_to_MPU9250.png "Wiring an MPU9250 to a BeagleBone Black")


Moving on to some [actual tests](Sensor-Testing)
