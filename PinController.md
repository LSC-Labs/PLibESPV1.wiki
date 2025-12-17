## PinController
To control a pin at the device, there are several classes in place

[CPinController](#cpincontroller) - the base class for pin control
[CInputPinController](#cinputpincontroller) - a input pin controller
[COutputPinController](#coutputpincontroller) - a output pin controller


### CPinController
The input pin controller has no constructor and no operator, it is the base for all pin controllers and remembers the pin number and if the logical activ status is high or low


### CInputPinController
> Input data control.

#### Sample
```
include <InputPinController.h>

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
`void setup(int nPin, bool bLowLevelIsOn, bool bWithPullUpOrDown)