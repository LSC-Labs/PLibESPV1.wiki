# :gear: CButton

> The button class is based on [CInputPinController](PinController#cinputpincontroller) and supports the framework:

- Debouncing - adjustable with `BUTTON_DEBOUNCING_TIME`
- Query the logical button state (on/off)
- Interrupt support - no polling necessary
- Logical on / off - HIGH or LOW can be defined as logical "on"
- Sends button pressed / released messages on the application message bus

```cpp
#include <Button.h>
```

## How it works

`startMonitoring()` attaches an interrupt handler and registers the button on the message bus.
The interrupt handler only remembers that the pin has changed - no events, no logging, no memory allocation in the
interrupt. On the next `MSG_APPL_LOOP` the pin is read again after the debouncing time. A stable new state is
sent as `MSG_BUTTON_ON` / `MSG_BUTTON_OFF`. Bouncing contacts therefore send one event per press / release.

> The events are sent in the loop context - you can process them without the restrictions of an interrupt.

## Sample

```cpp
CButton oButton(D3);              // active low, internal pull up

void setup() {
    oButton.startMonitoring();    // interrupt + message bus
}

// In a module:
int receiveEvent(const void *pSender, int nMsg, const void *pMessage, int nInfo) override {
    if(nMsg == MSG_BUTTON_ON && nInfo == D3) {
        Appl.MsgBus.sendEvent(this, MSG_REBOOT_REQUEST, "Button", 0);
    }
    return EVENT_MSG_RESULT_OK;
}
```

## Messages (sent)

| Message | pMessage | nMsgInfo | Description |
| --- | --- | --- | --- |
| `MSG_BUTTON_ON` | - | pin | Button pressed (logical on) |
| `MSG_BUTTON_OFF` | - | pin | Button released (logical off) |

## Constructors

```cpp
CButton()
CButton(int nPin, bool bLowLevelIsOn = true, bool bUsePullUpDown = true)
```

> Defines the pin, the level and if the internal pull up / down should be used
> (see [CInputPinController](PinController#cinputpincontroller)). With the default constructor call `setup()` later.

| Argument | Type | Description |
| --- | --- | --- |
| nPin | int | Pin of the button |
| bLowLevelIsOn | bool | `true` (default): LOW = pressed (button to GND). `false`: HIGH = pressed |
| bUsePullUpDown | bool | `true` (default): use the internal pull up (active low) or pull down (active high) |

## Members

`void setup(int nPin, bool bLowLevelIsOn = true, bool bUsePullUpDown = true)`
> Initializes the button (delayed initialization).

***

`void startMonitoring()`
> Starts the monitoring with an interrupt handler and registers the button on the application message bus.
> The button sends messages from now on.

***

`void stopMonitoring()`
> Stops the monitoring and detaches the interrupt handler. No further messages are sent.

***

`bool isPressed()`
> Returns `true`, if the button is logically on (pressed). Returns the debounced state while monitoring,
> otherwise the pin is read directly (polling, at most once per debouncing time).

## Preprocessor definitions

| Definition | Default | Description |
| --- | --- | --- |
| `BUTTON_DEBOUNCING_TIME` | `30` | Debouncing time in ms |
| `DEBUG_LSC_BUTTON` | | Shows debug information at runtime |
