The adapter with the supported boards is working automatically, letting the user know when action required by the on-board led or leds. Flashing light(s) means calibration mode and continuously on light(s) means waiting on serial terminal (*but only in debug mode*). It is that simple.

## Calibration
On every startup it tries to load calibration data from the long-term memory and decides if those values are still correct or out of sync. The algorithm triggers a calibration automatically if necessary.
Calibration can be triggered manually with powering the adapter while the `CAL_CHANNEL` is on full duty cycle. In other words the throttle must be up before start and it is automatically starts calibration on boot.
When the device is in calibration mode, the leds are flashing steady on the board, and all the channel minimum and maximum values are getting recorded. During this time move all the configured sticks and pots/switches on the transmitter remote to its extents. After there is no more new min's or max's found the algorithm finishing the calibration within `CAL_TIMEOUT` by checking and saving the values in the long-term memory (eeprom). Leds are flashing twice and turns off, the adapter is now available as joystick on the device it is plugged in.

## Configuration
There is a few configuration options which can be set before compiling the source code and then it is hard-coded into the program of the microchip. In most cases there is no need to use them, default config is just fine for most setup.

**Possible configuration options with description:**
```
// Configuration options
//  (Wiki: http://github.com/wireless-rc-adapter/wireless-rc-adapter/wiki)

// Input signal modulation (uncomment only one!)
#define PWM_RECEIVER  // Enable Pulse Width Modulation receiver
// #define PPM_RECEIVER  // Enable Pulse Position Modulation receiver

//#define CHANNELS 4  // Override the default 6 channels (PPM max: 8, PWM max: 6)

// Serial-Debug options for troubleshooting
//#define SERIAL_DEBUG  // Enable Serial Debug by uncommenting this line
//#define SERIAL_SPD 115200  // Set debug bitrate between 9600-115200 bps (default: 9600)

// Calibration settings
//#define CAL_TIMEOUT  8000  // Set auto-accept timout in ms for calibration (default: 5000)
//#define CAL_CHANNEL  3  // Set which channel can trigger calibration on boot (default: 3 or 1)
//#define CAL_DISABLE  // Uncommenting this line causes the calibration to be disabled (***)
// *** when calibration disabled, do not forget to set stick center and halfway below!

// Joystick settings, trim, etc
//#define STICK_CENTER 1500  // Configure custom stick center value (disables calibration! default: 1500)
//#define STICK_HALFWAY 500  // Define custom halfway value (disables calibration! default: 500)
//#define THRESHOLD 100  // Customize channel value detection threshold (disables calibration! default: 100)
//#define FUTABA  // Futaba PPM fix (disables calibration!)

// End of Configuration options
```

## Debug
There is a `SERIAL_DEBUG` option available in the source file. When the source code is compiled with this flag defined, then debug information will be printed to the serial terminal with `9600 bps` by default. This can be overridden with un-commenting the `SERIAL_SPD` line and setting a speed in bps. While Debug-mode is enabled there is no virtual joystick service, only the serial terminal. This is the default mode when the source being uploaded to a non '*Atmega 32u4*' board, like Nano or Uno.
