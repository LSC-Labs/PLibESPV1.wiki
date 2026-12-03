# RGB LED

- [CRGBLed](#crgbled) - control an RGB LED (color, blink, wave, brightness)
- [CSysStatusLed](#csysstatusled) - an RGB LED that shows the system state

***

## CRGBLed

An RGB LED, built from three [light switches](LightSwitch) (`RedLED`, `GreenLED`, `BlueLED`).

```cpp
#include <RGBLed.h>

CRGBLed oLed(D5, D6, D7);           // red, green, blue - common cathode

void loop() {
    oLed.blink(RGB_COLOR::CYAN, 200, 800);
    Appl.dispatch();
}
```

### Colors

`RGB_COLOR` is a bit mask: red = 1, green = 2, blue = 4.

| Color | Value |
| --- | --- |
| `BLACK` | 0 |
| `RED` | 1 |
| `GREEN` | 2 |
| `YELLOW` | 3 |
| `BLUE` | 4 |
| `PURPLE` | 5 |
| `CYAN` | 6 |
| `WHITE` | 7 |

### Constructor

```cpp
CRGBLed()                           // call setup() later
CRGBLed(int nRedPin, int nGreenPin, int nBluePin, bool bActiveLow = true)
```

| Argument | Type | Description |
| --- | --- | --- |
| nRedPin, nGreenPin, nBluePin | int | Pins of the color channels |
| bActiveLow | bool | `true` (default): common **cathode** LED (channel on = HIGH). `false`: common **anode** LED (channel on = LOW). The name is inverted to the behavior (kept for compatibility). |

### Members

| Member | Description |
| --- | --- |
| `void setup(int nRedPin, int nGreenPin, int nBluePin, bool bActiveLow = true)` | Configure the pins (delayed initialization). |
| `void setColor(RGB_COLOR eColor, bool bSwitchLeds = true)` | Set the color. With `bSwitchLeds` the channels are switched immediately. |
| `void setColor(int nColorBits, bool bSwitchLeds = true)` | Set the color as bit mask. |
| `void switchOn()` / `void switchOff()` | Switch the current color on / all channels off. |
| `void blink(RGB_COLOR eColor, unsigned long nOnMillis = 500, unsigned long nOffMillis = 500)` | Blink the color - call repeatedly. Also with `int nColorBits`. |
| `void wave(RGB_COLOR eColor, unsigned long ulFadeInMillis = 500, unsigned long ulFadeOutMillis = 500, unsigned long ulOnTime = 1000, unsigned long ulOffTime = 2000, int nMaxLevelInPercent = -1)` | Fade the color in / out - call repeatedly. Also with `int nColorBits`. |
| `void restartBlink()` / `void restartWave()` | Restart the cycle of all channels (keeps mixed colors in sync). |
| `void setBrightnessInPercent(RGB_COLOR eColor, int nBrightnessPercent)` | Set the brightness of the channels of a color. Also with `int nColorBits`. |
| `void showStartupFlashLight(int nDelayBetweenFlashes = 250)` | Short startup flash sequence (blocking). |
| `void runTests()` | Test sequence for all colors and brightness levels (blocking - diagnostics). |

***

## CSysStatusLed

An RGB LED that shows the system state. Register it on the message bus - no further code is needed.

```cpp
#include <SysStatusLed.h>

CSysStatusLed oStatusLed(D5, D6, D7);

void setup() {
    Appl.MsgBus.registerEventReceiver(&oStatusLed, "statusled");
}
```

### Shown states

Priority from top to bottom:

| State | LED |
| --- | --- |
| Reboot requested / shutdown | red |
| Firmware update running | yellow, fast blinking (50 ms) |
| Button pressed | green, fast blinking (100 ms) |
| Access point mode | blue |
| Station connected | green |
| Station connected, weak signal (RSSI < `STATUSLED_WEAK_RSSI`) | yellow |
| Station connection lost | red |
| No WiFi / connecting | yellow |

In normal operation the LED flashes shortly (`getNormalBlinkOnTime()` = 50 ms every `getNormalBlinkOffTime()` = 10 s).

### Messages (received)

| Message | Reaction |
| --- | --- |
| `MSG_APPL_LOOP` | Updates the LED (`updateLED()`) |
| `MSG_REBOOT_REQUEST`, `MSG_APPL_SHUTDOWN` | Red |
| `MSG_OTA_START`, `MSG_OTA_PROGRESS` / `MSG_OTA_END`, `MSG_OTA_ERROR` | Firmware update on / off |
| `MSG_BUTTON_ON` / `MSG_BUTTON_OFF` | Button pressed / released |
| `MSG_WIFI_CONNECTED`, `MSG_WIFI_STARTING`, `MSG_WIFI_ERROR`, `MSG_WIFI_DISABLED` | WiFi state |

### Own behavior

Derive from `CSysStatusLed` and override

| Member | Description |
| --- | --- |
| `virtual int receiveEvent(...)` | React on further messages (call the base class). |
| `virtual void updateLED()` | Set the LED according to the state. |
| `virtual unsigned long getNormalBlinkOnTime()` | On time of the normal flash (default 50 ms). |
| `virtual unsigned long getNormalBlinkOffTime()` | Off time of the normal flash (default 10000 ms). |

### Preprocessor definitions

| Definition | Default | Description |
| --- | --- | --- |
| `STATUSLED_WEAK_RSSI` | `-82` | Below this RSSI (dBm) the station LED is yellow |
| `STATUSLED_OTA_TIMEOUT` | `15000` | ms without OTA event - the firmware update is no longer shown |
