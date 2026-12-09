# Lesson 8: Launch

### Pre-requisites
* Complete previous sensor lessons
    * [Lesson 3: Temperature, Pressure, and Altitude](../lesson-3/README.md)
    * [Lesson 4: GPS Coordinates](../lesson-4/README.md)
    * [Lesson 5: Writing Data to SD Card Module](../lesson-5/README.md)
    * [Lesson 6: Bringing It All Together](../lesson-6/README.md)
    * [Lesson 7: Using the OLED Module](../lesson-7/README.md)
* [Thonny Python IDE](https://thonny.org/) installed on your computer
* All necessary hardware components

### Objectives
* Use all previous lessons to collect data from different modules and write to SD Card.
* Perform diagnostics on individual modules and display diagnostics to OLED module.

### Results
* A field-ready prototype of all modules capable of accurately and reliably collecting data.

## Steps

### Wire All the Modules into the Breadboard

**IMPORTANT** Before wiring your Pico, UNPLUG IT FROM YOUR COMPUTER. If plugged in while wiring, you risk damaging the Pico or SDCard reader.

It is recommended to wire each module in the order listed below. After you wire one module, test the code by uncommenting the code block for that module. By taking this approach, we can debug any modules that may not be working as expected using the troubleshooting techniques learned in pervious lessons.

Module/Controller Pin | Description | Breadboard (BB) / Pi Pico Pins
----------- | ----------- | ------------
**SSD1306 OLED Display** | |
GND          | (Ground): Connect to the ground pin on Pico | GND (38)
VCC          | (Voltage Common Collector): Provides power to the module. Connect to the 3.3V pin on Pico | 3.3V (36)
SCL          | (Serial Clock): Accepts clock pulses from the Pico to synchronize data transmission | I2C0 SCL / GP17 (22)
SDA          | (Serial Data): Used for data exchange | I2C0 SDA / GP16 (21)
**SD Card** | |
VCC         | (Voltage Common Collector): Provides power to the HW-125.  | VBUS 5v (40)
GND         | Ground | GND (38)
SCK         | (Serial Clock): Accepts clock pulses from the Pico to synchronize data transmission | GP10 (14)
MOSI        | (Master Out Slave In): SPI input to microSD card module | GP11 (15)
MISO        | (Master In Slave Out): SPI output from the microSD card module | GP12 (16)
CS          | (Chip Select): Control pin used to select one (or set) of devices on the SPI bus | GP13 (17)
**Pressure Temperature Sensor** | |
GND          | Ground | GND (38)
VIN          | (Voltage In): Provides power to the BMP-180.  | 3.3V (36)
SCL          | (Serial Clock): Accepts clock pulses from the Pico to synchronize data transmission | I2C1 SCL / GP19 (25)
SDA          | (Serial Data): Used for data exchange | I2C1 SDA / GP18 (24)
**GPS Sensor** | |
GND          | Ground | GND (38)
VCC          | (Voltage In): Provides power.  | 3.3V (36)
PPS          | (Pulse Per Second): Assists with synchronization | N/A
TXD          | (Transmit): Transmission pin used for serial communication | UART1 RX / GP5 (7)
RXD          | (Receive): Receiver pin used for serial communication | UART1 TX / GP4 (6)

![launch](assets/images/raspberry-pi-pico-launch.png)

Notice that the OLED display and the BMP-180 use two different I2C buses. The OLED uses I2C0 on GP16 and GP17. The BMP-180 uses I2C1 on GP18 and GP19. On the Raspberry Pi Pico, each GP pin can only be used by the I2C bus it is built for, so the bus number in your code (`I2C(0)` or `I2C(1)`) must match the pins you wired. Check your pinout diagram to see which pins belong to which bus.

> ⚠️ **WARNING: GPS AIRBORNE MODE**
> The GT-U7 is a u-blox compatible GPS module. Out of the box it runs in a "portable" mode meant for people and cars on the ground, and in that mode it stops reporting positions above 12,000 m (about 39,000 ft). Your balloon will fly much higher, so without a change you would lose most of the flight's GPS data. The lesson code calls `gtu7.setGPS_DynamicMode6()` at startup to switch the module into "airborne" mode and prints whether the module confirmed the change. Some GT-U7 boards use chips that ignore this command. If the code reports that airborne mode was *not* confirmed, do not fly that GPS module until a mentor has checked it.

### Main program

The steps in this section will use the previous hardware and driver sections to allow writing/reading to/from a CSV file, reading GPS data, and pressure/temperature data. This code also incorporates better exception handling and performs a diagnostic on startup, displaying the diagnostic to the OLED display module. The code example for this lesson is located in [Lesson 8: /src/main.py](https://github.com/StratoLab/telemetry/blob/main/raspberry-pi-pico/python/lesson-8/src/main.py).