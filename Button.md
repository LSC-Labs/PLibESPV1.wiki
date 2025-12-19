## CButton

> The button class is based on [CInputPinController](PinController#CInputPinController) and has features to support buttons:
- Debouncing function - adjustable
- Query the logical button state (on/off)
- Interrupt support - No polling necessary when using interrupts
- Logical On / Off - HIGH and LOW can be defined as logical "On" or "Off"
- Supports the Application message bus with button pressed messages

If you want to be informed, when the button status is changed, listen on the Application message bus (Appl.MsgBus).
### Module Support
|Element | Support
|-- |--
|Message Bus (send) | Sends messages on "Application Messagebus"


### Constructors
```
CButton()   
CButton(int nPin, bool bLowLevelIsOn = false, bool bUsePullUpDown = true)
```
> Define the pin, the level and if a internal pullup/down should be activated (see [CInputPinController](PinController#CInputPinController) ). See also setup() of CInputPinController for delayed initialization.


### Members
`void startMonitoring()`
> Starts the monitoring of the button with an interrupt handler. The button will send messages on the registered message bus.

##
`void stopMonitoring()`
> Stops the monitoring and deregisters the interrupt handler. No further messages will be sent.

##
`bool isPressed()`
> While polling (in the main loop) or requesting the status in your program, this function returns true, if the button is logical ON (pressed).

### Messages in context
|Message|Object|Details
|-- | -- |-- |
|MSG_BUTTON_ON | -null- | Pin Number
|MSG_BUTTON_OFF | -null- | Pin Number

### Preprocessor Definitions
|Definition|Details
|-- |-- |
| DEBUG_LSC_BUTTON | Shows debug information at runtime


