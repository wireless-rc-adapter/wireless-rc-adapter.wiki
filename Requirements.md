## Hardware
Following parts are necessary to build the adapter:
 - [**Sparkfun Pro Micro** (5v/16Mhz)](http://www.ebay.com/sch/i.html?_from=R40&_trksid=p2050601.m570.l1313.TR0.TRC0.H0.Xatmega32u4.TRS0&_nkw=atmega32u4&_sacat=0)
 - [**6 CH RC receiver** (PWM, 5v)](http://www.ebay.com/sch/i.html?_from=R40&_trksid=p2050601.m570.l1313.TR3.TRC2.A0.H0.Xfs-r6b.TRS0&_nkw=fs-r6b&_sacat=0)
 - [**Tactile SPST switch** (momentary pushbutton)](http://www.ebay.com/sch/i.html?_from=R40&_trksid=p2050601.m570.l1313.TR10.TRC2.A0.H0.Xspst+switch+smd.TRS0&_nkw=spst+switch+smd&_sacat=0)
 - [**some jumper wires** (female-female)](http://www.ebay.com/sch/i.html?_from=R40&_trksid=p2050601.m570.l1313.TR12.TRC2.A0.H0.Xjumper+wire+arduino.TRS0&_nkw=jumper+wire+arduino&_sacat=0)


## Software
The code is **mostly written for Sparkfun Pro Micro**, cause it is based on **ATmega 32U4** which can act as a game controller on USB. Although it may compile fine on other ```'32U4'``` boards also (eg. Leonardo).

Compiling requires Arduino IDE v1.8.2 at least and 2 external libraries.
 - [**Arduino Joystick Library**](http://github.com/MHeironimus/ArduinoJoystickLibrary)
 - [**PinChangeInterrupt Library**](http://github.com/NicoHood/PinChangeInterrupt)

Make sure these are installed properly before compiling, otherwise it will instantly fail.
Both them have clearly detailed instructions about installing in the README.md file.
