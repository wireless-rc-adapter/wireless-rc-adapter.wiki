Building the adapter and compiling the source-code needs only a compatible board with some cables and of course an RC receiver. However it is quite easy to assemble one and needs no soldering skills at all!

## Hardware 🛠️

### List of compatibe boards:

* ![Sparkfun](img/sparkfun.gif) [**Sparkfun Pro Micro**](https://www.sparkfun.com/products/12640) (5v/16Mhz)
* ![Arduino](img/arduino.gif) [**Arduino Leonardo**](https://www.arduino.cc/en/Main/Arduino_BoardLeonardo)
* ![Arduino](img/arduino.gif) [**Arduino Micro**](https://www.arduino.cc/en/Main/Arduino_BoardMicro)

```In theory other 'Atmega 32u4' based boards can also work...```

---

>### Example Parts-List
>Following parts are an example to build the adapter:
> 1. [Sparkfun Pro Micro](http://www.ebay.com/sch/i.html?_from=R40&_trksid=p2050601.m570.l1313.TR0.TRC0.H0.Xatmega32u4.TRS0&_nkw=atmega32u4&_sacat=0) (5v/16Mhz)
> 2. [6 CH RC receiver](http://www.ebay.com/sch/i.html?_from=R40&_trksid=p2050601.m570.l1313.TR3.TRC2.A0.H0.Xfs-r6b.TRS0&_nkw=fs-r6b&_sacat=0) (PWM, 5v)
>  3. [some jumper wires](http://www.ebay.com/sch/i.html?_from=R40&_trksid=p2050601.m570.l1313.TR12.TRC2.A0.H0.Xjumper+wire+arduino.TRS0&_nkw=jumper+wire+arduino&_sacat=0) (female-female)
>
> Of course it needs a compatible RC transmitter also!

## Software 💿
Compiling and uploading the source code needs Arduino IDE version 1.8.2 at least, but the best to go with is the latest:
[Download official Arduino IDE](https://www.arduino.cc/en/Main/Software)

Necessary 3rd party libraries have been integrated into the source code, there is no need to install anything further.
