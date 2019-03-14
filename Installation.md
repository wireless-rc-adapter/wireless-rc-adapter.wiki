Most of the supported platforms will automatically recognize the game-controller and should work out-of-the-box. Although there are some exceptions, but on this page you can find solution for all:

## Windows ![Windows computers, laptops, tablets](img/windows-big.png)
First of all make sure the proper drivers are installed for your board. The OS may have already recognized the board and installed a driver. You can always check that in the '*Device Manager*' by running the command `devmgmt.msc` after pressing `Win+R` keys.

 * ![Sparkfun](img/sparkfun.gif) **Sparkfun** boards drivers are available on their product page with a nice [detailed tutorial](https://learn.sparkfun.com/tutorials/pro-micro--fio-v3-hookup-guide/installing-windows) of installation. The boards also needs to be added to the *Arduino IDE* and this also in the [second part of the tutorial](https://learn.sparkfun.com/tutorials/pro-micro--fio-v3-hookup-guide/installing-windows#windows_boardaddon).

 * ![Arduino](img/arduino.gif) **Arduino** boards and many of its clones have the drivers in the installation directory. There is a [great tutorial](https://www.arduino.cc/en/Guide/DriverInstallation) about this topic on arduinos homepage. These boards doesn't have to be installed in the *Arduino IDE*, they already under ```boards``` menu.

## Mac OS ![Mac OS X desktops, notebooks](img/mac-big.png)
I'm not going to name names also, but installing boards on Mac OS X and Linux is a lot easier than on other OS's...

 * ![Sparkfun](img/sparkfun.gif) **Sparkfun** boards on a Mac must [follow these steps](https://learn.sparkfun.com/tutorials/pro-micro--fio-v3-hookup-guide/installing-mac--linux) here to get your Pro Micro ready-to-go on your computer. It includes installation in the *Arduino IDE* as well.

 * ![Arduino](img/arduino.gif) **Arduino**

## Linux ![Linux systems](img/linux-big.png)
Same goes with driver installation on Linux systems: quite easy and can be done in the matter of seconds. Really almost the as with a Mac.

 * ![Sparkfun](img/sparkfun.gif) **Sparkfun** boards on a Linux should [follow these steps](https://learn.sparkfun.com/tutorials/pro-micro--fio-v3-hookup-guide/installing-mac--linux) here to get your Pro Micro ready-to-go on your computer. It includes installation in the *Arduino IDE* as well.

 * ![Arduino](img/arduino.gif) **Arduino**

## Android ![Android phones, tabs](img/android-big.png)
*Android* system needs to be at least version 4.0+ (*Ice Cream Sandwich*) to have USB game-controller support. Besides these requirements, it should work out-of-the-box.

 * ![Sparkfun](img/sparkfun.gif) **Sparkfun** Plug & Play!
 * ![Arduino](img/arduino.gif) **Arduino** Plug & Play!

Connecting the *Arduino* to a mobile device needs a `USB-OTG` converter cable. In case you have to buy one for this purpose, then look for a `USB OTG mini` cable which plugs direct into the *Arduino*.


## iOS ![iPhone, iPad](img/apple-big.png)
> Work in progress...

 * ![Sparkfun](img/sparkfun.gif) **Sparkfun** Just plug and let's see if its playing nice...
 * ![Arduino](img/arduino.gif) **Arduino** Just plug and it should play nice...

There is only a little and very mixed information about iOS compatibility and i also have no device to test with. Experiences and feedback is appreciated!
In theory it should work nice with iOS just as it does on Android!
