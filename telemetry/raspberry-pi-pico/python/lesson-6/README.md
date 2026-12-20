# Lesson 6: Bringing It All Together

### Pre-requisites
* Complete previous sensor lessons
    * [Lesson 3: Temperature, Pressure, and Altitude](../lesson-3/README.md)
    * [Lesson 4: GPS Coordinates](../lesson-4/README.md)
    * [Lesson 5: Writing Data to SD Card Module](../lesson-5/README.md)
* [Thonny Python IDE](https://thonny.org/) installed on your computer
* All necessary hardware components

### Objectives
* Use all previous lessons to collect data from different modules and write to SD Card

### Results
* A functioning prototype of all modules collecting data and writing to SD Card
* Read results from SD Card and print to console
<br><br>

### Video Walk-through
In addition to the reading below, you can watch this [video](assets/videos/Lesson6.mp4?raw=true) for guidance!
<br><br>

## Steps

### Wire All the Modules into the Breadboard

**IMPORTANT** Before wiring your Pico, UNPLUG IT FROM YOUR COMPUTER. If plugged in while wiring, you risk damaging the Pico or SDCard reader.

Module/Controller Pin | Description | Breadboard (BB) / Pi Pico Pins
----------- | ----------- | ------------
**SD Card Module** | |
VCC         | (Voltage Common Collector): Provides power to the HW-125.  | VBUS 5v (40)
GND         | Ground | GND (38)
SCK         | (Serial Clock): Accepts clock pulses from the Pico to synchronize data transmission | GP10 (14)
MOSI        | (Master Out Slave In): SPI input to microSD card module | GP11 (15)
MISO        | (Master In Slave Out): SPI output from the microSD card module | GP12 (16)
CS          | (Chip Select): Control pin used to select one (or set) of devices on the SPI bus | GP13 (17)
**GPS Sensor** | |
GND          | Ground | GND (38)
VCC          | (Voltage In): Provides power.  | 3.3V (36)
PPS          | (Pulse Per Second): Assists with synchronization | N/A
TXD          | (Transmit): Transmission pin used for serial communication | UART1 RX / GP5 (7)
RXD          | (Receive): Receiver pin used for serial communication | UART1 TX / GP4 (6)
**Pressure Temperature Sensor** | |
GND          | Ground | GND (38)
VIN          | (Voltage In): Provides power to the BMP-180.  | 3.3V (36)
SCL          | (Serial Clock): Accepts clock pulses from the Pico to synchronize data transmission | I2C1 SCL / GP19 (25)
SDA          | (Serial Data): Used for data exchange | I2C1 SDA / GP18 (24)

![bringing-it-all-together](assets/images/pi-pico-bringing-it-all-together.png)

> ⚠️ **WARNING: GPS AIRBORNE MODE**
> The GT-U7 is a u-blox compatible GPS module. Out of the box it runs in a "portable" mode meant for people and cars on the ground, and in that mode it stops reporting positions above 12,000 m (about 39,000 ft). Your balloon will fly much higher, so without a change you would lose most of the flight's GPS data. The lesson code calls `gtu7.setGPS_DynamicMode6()` at startup to switch the module into "airborne" mode and prints whether the module confirmed the change. Some GT-U7 boards use chips that ignore this command. If the code reports that airborne mode was *not* confirmed, do not fly that GPS module until a mentor has checked it.

### Main program

The steps in this section will use the previous hardware and driver sections to allow writing/reading to/from a CSV file, reading GPS data, and pressure/temperature data. The code example for this lesson is located in [Lesson 6: /src/main.py](https://github.com/StratoLab/telemetry/blob/main/raspberry-pi-pico/python/lesson-6/src/main.py).

1. Using Thonny, open the `main.py` file in [Lesson 6: /src/main.py](https://github.com/StratoLab/telemetry/blob/main/raspberry-pi-pico/python/lesson-6/src/main.py).

1. Verify that the libraries from earlier lessons are on your Raspberry Pi Pico:
    * The `drivers` folder contains `__init__.py`, `bmp180.py` (Lesson 3) and `gtu7.py` (Lesson 4).
      <br>![Thonny Files panel showing the drivers folder on the Pico with bmp180.py, gtu7.py and __init__.py](assets/images/FinishedFiles.png)
    * The `sdcard` library is installed (Lesson 5). In Thonny, _Tools > Manage Packages_ lists it as installed.

1. Run the script.
   
    ![run-script](assets/images/thonny-3.png)

    Output will be generated to the console in Thonny describing the actions being taken. You will also see a new directory created on the SD card called `/sd` if using the example code. Within this folder is a called called `data.csv`. You may choose to download this file to your computer and open the file using a program such as Microsoft Excel to read the data in a more familiar program.

    ![output](assets/images/Output.png)


**Congratulations! You have successfully completed Lesson 6.**

<br>

## Want more?
If you have finished with the base lesson, check out the items below.
<br><br>

Update the code to do any/all of the following:
1. Change the order/format of the output file data to your liking.
1. Write the output as fast as the modules can be read. What is your speed? 😵

Things to think about, validate, and/or try:
* Is the data being written out correct? 🤔
* What are some things you could do to test all the modules at once?
<br><br>

## Challenge 
Introduce in-line testing for the GTU-7 function.

This challenge will introduce you to using the [Python assert keyword](https://www.w3schools.com/python/ref_keyword_assert.asp) to test whether certain conditions in your code return `True` or `False`. Assertions can be a very useful approach to testing your code when a potential cause for error may already be known. A common example is using a type assertion, or verifying the type of data being used in the program. Simply put, if you expect an `int` but a `str` exists, your assertion would return `False`.

A successful implementation of this code will result in the following:
* Modifying your code to use `assert` to validate individual pieces of data being returned from the GTU-7 module
* Modifying your code to enable or disable assertions, thus adding a "debug" or "testing" capability to your code
* Print statements indicating a success or failure:

  ```
  GTU7_GPGGA : OK
  GTU7_GPRMC : OK
  ```

As you think through this code, also consider how you might add assertions to other functions such as the BMP-180 or SDCard. Additionally, how might this technique prove useful in the field on launch day when a computer is not available? What component is missing from our configuraiton so far that might help us display outputs of our debugging statements?

<details>
<summary>Expand to see an example GTU7 function modified to use assert statements</summary>

You may choose to add this code to your `main.py` as a means to clear contents from the SD card.

```python


...


def init_gtu7(test=True): # By defaulting test to `True`, debugging always runs. If you do not want
                          # debugging to run, call this function and pass in a value of `False`.
                          # For example: `gtu7 = init_gtu7(False)`
    uart = UART(1,
                baudrate=9600,
                timeout=3600,
                tx=Pin(4),
                rx=Pin(5))

    gtu7 = gpsdriver.GTU7(uart)
    
    if test:
        try:
            assert len(gtu7.gpgga()) == 4 # If the length of GPGGA data returned is anything but 4, fail the test
        except AssertionError:
            print("GTU7_GPGGA : ERR")
        else:
            print("GTU7_GPGGA : OK")

        try:
            assert len(gtu7.gprmc()) == 5 # If the length of GPRMC data returned is anything but 5, fail the test
        except AssertionError:
            print("GTU7_GPRMC : ERR")
        else:
            print("GTU7_GPRMC : OK")

    return gtu7


...


```
</details>

## Troubleshooting

* Errors related to individual modules

    If you encounter an error not listed in this section, review the troubleshooting sections of previous lessons for modules you suspect might be causing errors. In each lesson for the modules you will find more example errors and how to fix them.

* `ERROR: No module named (drivers, sdcard, ...)`
    
    If you see this error it means Python is not able to locate a module to be imported. This can occur because the version of MicroPyhon you are using does not support the module you are trying to import. For `drivers`, ensure the `drivers` folder and its contents, `__init__.py`, `bmp180.py` and `gtu7.py`, are saved to the Raspberry Pi Pico device and _not_ your computer. For `sdcard`, install the library with Thonny's _Tools > Manage Packages_ as described in Lesson 5.

    Example error message:
    ```sh
    Traceback (most recent call last):
      File "<stdin>", line 2, in <module>
    ImportError: no module named 'drivers'
    ```
* Validate that the SD card is 32GB or smaller formatted to FAT32 ([How to Format SD Card on Mac, Windows, Android and Camera](https://www.cisdem.com/resource/how-to-format-sd-card.html) and [partitioning](assets/images/sdCardFormat.gif))

## Reference Material
* [How to Format SD Card on Mac, Windows, Android and Camera](https://www.cisdem.com/resource/how-to-format-sd-card.html)
* [Raspberry Pi Pico Pinout](https://datasheets.raspberrypi.com/pico/Pico-R3-A4-Pinout.pdf)
* [Raspberry Pi Pico SDK](https://datasheets.raspberrypi.com/pico/raspberry-pi-pico-python-sdk.pdf)
* [MicroPython releases for Pico](https://micropython.org/download/rp2-pico/)
* [MicroPython libraries](https://docs.micropython.org/en/latest/library/index.html)

## Need help?
Watch the walk-through [video](assets/videos/Lesson6.mp4?raw=true) for guidance!
