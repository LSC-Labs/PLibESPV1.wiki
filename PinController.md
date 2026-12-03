# PinController

To control a pin of the device, there are several classes in place:

- [CPinController](#cpincontroller) - the base class for pin control
- [CInputPinController](#cinputpincontroller) - an input pin controller
- [COutputPinController](#coutputpincontroller) - an output pin controller

***

## CPinController

The base class of all pin controllers. It has no public members and remembers the pin number (`-1` = not configured)
and if the logical active state is HIGH or LOW.

***

## CInputPinController

> Input data control.
> The input is processed on a logical level, depending on the level mode. The state if the pin is **active**
> depends on this mode.

```cpp
#include <InputPinController.h>

CInputPinController oIn1;                     // call setup() later
CInputPinController oIn2(D2, true, true);     // active low with internal pull up
```

### Constructors

`CInputPinController()`
> Creates the instance with defaults. You have to call `setup(...)` later to initialize the pin.

`CInputPinController(int nPin, bool bLowLevelIsOn = true, bool bWithPullUpOrDown = false)`
> Creates the instance and initializes the pin immediately.

| Argument | Type | Description |
| --- | --- | --- |
| nPin | int | Number of the pin |
| bLowLevelIsOn | bool | If `true`, LOW is handled as logical ON (active low) |
| bWithPullUpOrDown | bool | If `true`, the internal pull resistor is used - see below |

Internal pull resistors (`bWithPullUpOrDown`):

| Mode | Resistor | Available |
| --- | --- | --- |
| active low | pull up | all pins, except ESP8266 GPIO16 and ESP32 GPIO34..39 |
| active high | pull down | ESP32: all pins except GPIO34..39. ESP8266: GPIO16 only - other pins need an external pull down resistor |

### Members

`virtual void setup(int nPin, bool bLowLevelIsOn = true, bool bWithPullUpOrDown = false)`
> Initializes the controller - needed after the default constructor. It can also be called at runtime to reconfigure
> the pin. If you reconfigure the object to another pin, the first pin stays "as is" and is not "deinitialized".

***

`virtual bool isPinLogicalOn()`
> Returns `true`, if the pin is logically on - depending on the level mode. With `bLowLevelIsOn` the result is
> `true` if the pin is LOW.

***

`virtual bool isPinLogicalOff()`
> The counterpart of `isPinLogicalOn()` for readable code.

***

`virtual bool canSendInterrupts()`
> Returns `true`, if the pin is able to raise interrupts when the level changes.
> Used by higher classes like [CButton](Button).

***

## COutputPinController

> Output control - on / off and PWM level.

```cpp
#include <OutputPinController.h>

COutputPinController oOut1;                   // call setup() later
COutputPinController oOut2(D4, false);        // active low (i.e. built-in LED of the ESP8266)
```

> [!IMPORTANT]
> For **output** pins the flag `bLowLevelIsOn` works **inverted** to its name (kept for compatibility with existing projects):
> - `bLowLevelIsOn = true`: ON writes HIGH, OFF writes LOW - active high (LED from GPIO to GND, common cathode RGB LED)
> - `bLowLevelIsOn = false` (default): ON writes LOW, OFF writes HIGH - active low (LED from VCC to GPIO, common anode RGB LED, ESP8266 built-in LED)
>
> PWM levels follow the same rule. Input pins use the flag as named.

### Constructors

`COutputPinController()`
> Creates an unconfigured instance. You have to call `setup(...)` later.

`COutputPinController(int nPin, bool bLowLevelIsOn = false)`
> Creates the instance and initializes the pin immediately.

| Argument | Type | Description |
| --- | --- | --- |
| nPin | int | Number of the pin |
| bLowLevelIsOn | bool | `true` = active HIGH, `false` = active LOW (inverted - see above) |

### Members

`virtual void setup(int nPin, bool bLowLevelIsOn = false)`
> Initializes the controller - needed after the default constructor, can be called at runtime to reconfigure.

***

`virtual bool isOn()`
> Returns the logical state of the pin (ON = `true`, OFF = `false`).

***

`virtual void switchOn()`
> Switches the pin to logical ON with the current output level (see `setOutputLevelInPercent()`).

***

`virtual void switchOff()`
> Switches the pin to logical OFF.

***

`virtual bool toggleSwitch()`
> Switches the pin to the logical opposite. Returns the new state (ON = `true`).

***

`virtual void setOutputLevelInPercent(int nLevelInPercent = 100)`
> Sets the output level for the ON state in percent, using PWM for levels below 100.
> Values out of range are corrected to 0 or 100. If the pin is on, the new level is applied immediately.
> PWM only works with pins supporting it.

***

`virtual int getOutputLevelInPercent()`
> Returns the output level set by `setOutputLevelInPercent()` (cached value - a direct change of the pin is not reflected).

### Constants

| Define | Value |
| --- | --- |
| `DEVICE_STATE_UNKNOWN` | -1 |
| `DEVICE_STATE_ACTIVE` | 1 |
| `DEVICE_STATE_INACTIVE` | 0 |
