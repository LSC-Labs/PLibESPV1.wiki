## SimpleDelay
Eases the handling of timer and delays in loops.
Uses a timestamp to see, if a time period has elapsed. Can be restartet.

`include <SimpleDelay.h>`

`CSimpleDelay();`

`CSimpleDelay(2000,true);`

### Members

#### CSimpleDelay(unsigned long ulDelayMillis, bool bStartNow)
| Argument | Value | Meaning
|:-- |:-- |:--
|ulDelayMillis | unsigned long | milliseconds for the delay to wait until it becomes done..
|bStartNow| bool (optional) | starts immediately the time - otherwise the starttime will become 0,

#### bool isDone()
Asks the timer if the time has expired.

Returns (bool):
- true, when the timer has expired, the delay time is reached,
- false, when you have still to wait

#### void reset()
Reset / Stops the time by setting Start AND Delay to 0.

 

 
| Argument | Value | Meaning
|:-- |:-- |:--
|ulMillies | unsigned long | milliseconds for the delay to wait until it becomes done..
|bStart| bool | starts immedialtily the time - otherwise the starttime will become 0,


### Preprocessor Macros
| Name | Value | Meaning
|:-- |:-- |:--
|LSC_DEBUG_APPL ||Inserts Debug Information into the code


