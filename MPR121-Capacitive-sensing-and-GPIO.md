The MPR121 may not be the best choice for future development - after having bought a couple I found they've been discontinued, although for the moment (late 2017) there seem to be plenty of boards available. 

Basic hardware capabilities
---------------------------

The usual use is as 12 capacitive touch switch inputs via the i2c bus, but all 12 can be used as general input and 8 of them can be used as outputs with LED driving capability. The capacitive sensing includes a number of config options for filtering and thresholds, giving hardware debouncing. The GPIO side has config options for pull-ups and downs, and output options.

The address is configurable, so you can have up to 4 of them connected to the pi.

Datasheets
----------

* [Main datasheet](http://cache.freescale.com/files/sensors/doc/data_sheet/MPR121.pdf)
* Application notes

Boards
------

There are any number of cheap MPR121 breakout boards available on ebay, amazon and the like. They tend to be minimal and cheap, and I've not tried them. The more expensive [Adafruit board](https://www.adafruit.com/product/1982) includes level shifters and LEDs so they're a little more versatile. Sparkfun have discontinued 

Libraries
---------

Initially using the [Adafruit_Python_MPR121](https://github.com/adafruit/Adafruit_Python_MPR121) library which in turn depends on [Adafruit_Python_GPIO](https://github.com/adafruit/Adafruit_Python_GPIO) although it doesn't work on recent kernels without this patch ([pull request](https://github.com/adafruit/Adafruit_Python_GPIO/pull/74/files) not yet merged).

The library is somewhat limited in that it only provides capacitive input, and its threshold setting seems not to be working properly. As the intention is to support the thresholds, and close to the full GPIO capability of the MPR121, it looks like we'll first need to extend the library capabilities.