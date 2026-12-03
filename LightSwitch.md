# :gear: CLightSwitch

The light switch supports you to handle a light / LED:

- switch on / off, toggle
- set the brightness (PWM)
- blink the light
- wave the light (fade in - hold - fade out - hold)

Blink and wave do not block: call them repeatedly (i.e. in every loop) - they change the output when the time
of the current phase has elapsed.

The light switch is based on the [COutputPinController](PinController#coutputpincontroller) - all its members
(`switchOn()`, `switchOff()`, `toggleSwitch()`, `isOn()`, ...) are available.

```cpp
#include <LightSwitch.h>
```

## Constructor

```cpp
CLightSwitch oLed;                        // call setup() later
CLightSwitch oLed(nPin, bLowLevelIsOn);
```

| Argument | Type | Description |
| --- | --- | --- |
| nSwitchPin | int | Pin of the light |
| bLowLevelIsOn | bool | `true` (default): active HIGH - **inverted to the name**, see [COutputPinController](PinController#coutputpincontroller). `false`: active LOW (i.e. built-in LED of the ESP8266). |

## Members

`void blink(unsigned long ulOnMillis = 1000, unsigned long ulOffMillis = 1000)`
> Blinks the light. Call repeatedly.

| Param | Type | Description |
| --- | --- | --- |
| ulOnMillis | unsigned long | On time of the blink sequence in milliseconds |
| ulOffMillis | unsigned long | Off time of the blink sequence in milliseconds |

```cpp
// Blinks with 1 second on and 0.5 seconds off
void loop() {
    oLed.blink(1000, 500);
    Appl.dispatch();
}
```

***

`void restartBlink()`
> Restarts the blink cycle - the next `blink()` call starts with the on phase.

***

`void wave(unsigned long ulFadeInMillis = 200, unsigned long ulFadeOutMillis = 200, unsigned long ulOnTime = 1000, unsigned long ulOffTime = 1000, int nMaxLevelInPercent = -1)`
> Fade in - hold on - fade out - hold off. Call repeatedly.

| Param | Type | Description |
| --- | --- | --- |
| ulFadeInMillis | unsigned long | Fade in time in milliseconds |
| ulFadeOutMillis | unsigned long | Fade out time in milliseconds |
| ulOnTime | unsigned long | On time in milliseconds |
| ulOffTime | unsigned long | Off time in milliseconds |
| nMaxLevelInPercent | int | Max. brightness of the on phase (10 - 100). Smaller values (default `-1`) use the current brightness. |

***

`void restartWave()`
> Restarts the wave cycle - the next `wave()` call starts fading in from 0.

***

`void setBrightness(int nLevelInPercent = 100)`
> Sets the brightness of the light in percent (0 - 100). If the light is on, the new level is applied immediately.

***

`int getBrightness()`
> Gets the current brightness of the light in percent (0 - 100).

***

`void runTests()`
> Switches the light on and off twice and prints the result to Serial (blocking - for diagnostics only).

## See also

- [CRGBLed](RGBLed) - three light switches as RGB LED
