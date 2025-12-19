## :gear: CButton

> The button class is based on [CInputPinController](PinController#CInputPinController) and supports the framework:
- Debouncing function - adjustable
- Query the logical button state (on/off)
- Interrupt support - No polling necessary when using interrupts
- Logical On / Off - HIGH and LOW can be defined as logical "On" or "Off"
- Supports the Application message bus with button pressed messages

<table>
   <tr><th>:gear: Module</th><th>Supports</th></tr>
   <tbody>
      <tr>
         <td>Message Bus (send)</td>
         <td>Sends messages on the Application Message Bus
            <table>
               <tr><td>MSG_BUTTON_ON</td><td>-null-</td><td>Button Pin</td></tr>
               <tr><td>MSG_BUTTON_OFF</td><td>-null-</td><td>Button Pin</td></tr>
            </table>
         </td>
      </tr>
   </tbody>
</table>


> [!IMPORTANT] 
> When processing the messages of this module, keep in scope, that the message comes inside an interrupt - so don't waste time.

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



### Preprocessor Definitions
|Definition|Details
|-- |-- |
| DEBUG_LSC_BUTTON | Shows debug information at runtime


