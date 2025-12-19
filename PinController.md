## PinController
To control a pin at the device, there are several classes in place

- [CPinController](#cpincontroller) - the base class for pin control
- [CInputPinController](#cinputpincontroller) - a input pin controller
- [COutputPinController](#coutputpincontroller) - a output pin controller


### CPinController
The input pin controller has no constructor and no operator, it is the base for all pin controllers and remembers the pin number and if the logical activ status is high or low


### CInputPinController
> Input data control.
> The input will be processed on a logical level, depending on the level mode. The state if the pin is **activ** depends on this mode.

#### Sample
```
#include <InputPinController.h>

CInputPinController oIn1 = CInputPinController();   
CInputPinController oIn2 = CInputPinController(2,true,true);   
```

#### Constructor(s)
`CInputPinController()`
> Creates the instance with defaults. You have to call setup(...) later to initialize the pin

`CInputPinController(int nPin, bool bLowLevelIsOn = true, bool bWithPullUpOrDown = false)`
> Creates the instance and initializes the pin immediately.

|argument|type|description
|-- |-- |--
|nPin | int| Number of the pin
|bLowLevelIsOn | bool | If true, low level will be handled as logical ON
|bWithPullUpOrDown | bool | If true, the internal pull up / down should be used


#### Members
##
`void setup(int nPin, bool bLowLevelIsOn = true, bool bWithPullUpOrDown = false)`

If you used the default constructor without parameters, you have to call this member function to initialize the controller in the setup. It can also be called after the constructor with parameters or at runtime to reconfigure the I/O pin.
If you are reconfiguring the object to reflect to another pin, the first pin defined will be in the state "as is" and will not be "deinitialized".

|argument|type|description
|-- |-- |--
|nPin | int| Number of the pin
|bLowLevelIsOn | bool | If true, low level will be handled as logical ON
|bWithPullUpOrDown | bool | If true, the internal pull up / down should be used

##
`bool isPinLogicalOn()`

> Returns true, if the pin is logical on - depending on the level mode. If LowLevelIsOn was true in setup or constructor, the result of this function will be true, if the pin has a low level, otherwise false.

##
`bool isPinLogicalOff()`
> Is the counterpart of `isPinLogicalOn()` and for simple usage and readable code.

##
`bool canSendInterrupts()`
> Becomes true, if the pin is able to initiate interrupts when the level changes.
> This can be used by higher classes like [CButton](button) 


### COutputPinController
> Output data control.
> The input will be processed on a logical level, depending on the level mode. The state if the pin is **activ** depends on this mode.

#### Sample
```
#include <OutputPinController.h>

COutputPinController oIn1 = COutputPinController();   
COutputPinController oIn2 = COutputPinController(2,true);   
```

#### Constructor(s)
`CInputPinController()`
> Creates the instance with defaults. You have to call setup(...) later to initialize the pin

`CInputPinController(int nPin, bool bLowLevelIsOn = false)`
> Creates the instance and initializes the pin immediately.

|argument|type|description
|-- |-- |--
|nPin | int| Number of the pin
|bLowLevelIsOn | bool | If true, low level will be handled as logical ON


#### Members
##
`void setup(int nPin, bool bLowLevelIsOn = false)`

If you used the default constructor without parameters, you have to call this member function to initialize the controller in the setup. It can also be called after the constructor with parameters or at runtime to reconfigure the I/O pin.
If you are reconfiguring the object to reflect to another pin, the first pin defined will be in the state "as is" and will not be "deinitialized".

|argument|type|description
|-- |-- |--
|nPin | int| Number of the pin
|bLowLevelIsOn | bool | If true, low level will be handled as logical ON

##
`bool isOn()`

> Queries the logical status of the pin..

Result will be the state (ON == true, or OFF == false)

##
`void switchOn()`

> switch the pin to logical ON. Depending of level mode, this can be high or low.

##
`void switchOff()`

> switch the pin to logical OFF. Depending of level mode, this can be high or low.

##
`bool toggleSwitch()`

> switch the pin to the logical opposite. If it is currently "logical OFF", the new state will be "logical ON".

Result will be the new state (ON == true, or OFF == false). 

@see also `isOn()`

##
`setOutputLevelInPercent(int nLevelInPercent = 100)`

> Will set the Output Level to the requested percent by using the PWM for pins supporting this feature.
> This will only work with pins, supporting the feature (PWM)

|argument|type|description
|-- |-- |--
|nLevelInPercent | int| A number between 0 and 100. If the number is out of this range, it will be corrected to the next boundary, either 0 or 100.

##
`int getOutputLevelInPercent()`

> Will get the current Output Level, requested by the last call to setOutputLevelInPercent(xx).
> The value is the internal cached value. If you change the value of the pin directly, it will NOT be reflected here correctly.

|argument|type|description
|-- |-- |--
|nLevelInPercent | int| A number between 0 and 100. If the number is out of this range, it will be corrected to the next boundary, either 0 or 100.

Result will be the current level in percent between 0 and 100.







