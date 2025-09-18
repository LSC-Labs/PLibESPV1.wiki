## SimpleDelay
Eases the handling of timer and delays in loops.
Uses a timestamp to see, if a time period has elapsed. Can be restartet.

`include <SimpleDelay.h>`

`CSimpleDelay(2000);`

or

`CSimpleDelay oDelay = new CSimpleDelay(2000,false);`

### Members

#### CSimpleDelay(unsigned long ulMillis, bool bStart)
| Argument | Value | Meaning
|:-- |:-- |:--
|ulMillies | unsigned long | milliseconds for the delay to wait until it becomes done..
|bStart| bool | starts immediately the time - otherwise the starttime will become 0,

#### bool isDone()
Returns:
- true, when the timer has expired, the delay time is reached,
- false, when you have still to wait


 
| Argument | Value | Meaning
|:-- |:-- |:--
|ulMillies | unsigned long | milliseconds for the delay to wait until it becomes done..
|bStart| bool | starts immedialtily the time - otherwise the starttime will become 0,


### Preprocessor Macros
| Name | Value | Meaning
|:-- |:-- |:--
|LSC_DEBUG_APPL ||Inserts Debug Information into the code


