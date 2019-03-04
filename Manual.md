The Pro Micro boards usually have 2 leds side-by-side, which are sometimes labeled as the TX and RX. These are used to reflect the actual state of the adapter. On every startup flashing twice, then one of them is going of, the other one stays on. This means booted up successfully and ready to play. When both of them stays on, that means the adapter is in calibration mode.

---

## Calibration
The device needs to be calibrated on first use and recommended to continue to do it regularly. It happens automatically when there is no data in the eeprom or it is not readable. Otherwise it must be powered on while pushing the button to get into ```Calibration-mode```. The process is the same as everywhere: ```sticks/pots/switches on all channels must be moved to their extents```. Preferably more than once and with ```steady, slow motion```. During calibration, both leds on a Pro Micro should be lit up. When there is enough calibration data it will store it in the eeprom and switch to Live-mode automatically. ```It is also possible to finish calibration and save values by pressing the button once```.

---

## Debug
There is a ```DEBUG_ENABLE``` option available in the source file. When it is compiled with this flag set to ```TRUE```, then debug information will be printed to terminal. While Debug-mode is enabled there is no virtual joystick on os, only terminal. One can observe here the raw input of the channels.
