## CSimpleDelay
Eases the handling of delays and timers for modules or functions running in loops.
Uses a timestamp to see, if a time period has elapsed - does not block the processing.

### Sample

```
include <SimpleDelay.h>

CSimpleDelay oDelay1 = CSimpleDelay();            // Creates an instance with default - starts immediately
CSimpleDelay oDelay2 = CSimpleDelay(2000,true);   // Creates an instance with time and starts it immediately
```



***
### Constructor
#### CSimpleDelay(unsigned long ulDelayMillis, bool bStartNow)
Creates the object
| Argument | Value | Meaning
|:-- |:-- |:--
|ulDelayMillis | unsigned long (optional) | milliseconds for the delay to wait until it becomes done. If not specified, the timer is stopped.
|bStartNow| bool (optional - default = true) | true == starts immediately the timer, false == the timer becomes inactive.

### Members
***

#### void start(unsigned long ulDelayMillis, bool bStartNow)
Starts the timer again, if defined with a new time.
| Argument | Value | Meaning
|:-- |:-- |:--
|ulDelayMillis | unsigned long (optional) | milliseconds for the delay to wait until it becomes done. If 0, the previous delay time stays in place, otherwise this is the new delay time.
|bStartNow| bool (optional - default = true) | starts immediately the timer - otherwise the timer will be inactive.

***

#### void stop()
Stops the timer (Start time becomes 0)

***

#### void reset()
Reset / Stops the time by setting Start AND Delay to 0. If you want to reuse the timer, you have to specify a new delay time.

***

#### bool isActive()
Asks if the delay time is active or stopped (Start time is 0).

Returns a bool (true/false) value.

***

#### bool isDone()
Asks the timer if the delay time has expired. If the timer is inactive, the result is always false.

Returns a bool (true/false) value:
- true, when the timer has expired, the delay time is reached,
- false, when you have still to wait

***

#### unsigned long getElapsed()
Gets the elapsed time, since the timer has beed started.

Even if the timer is stopped or is done, the elapsed time will still be counted. If the timer is stopped or was reseted, the result is the time, since the system is up and running in milliseconds.

***

#### unsigned long getRemaining()
Gets the remaining time until the delay time is reached.

Returns an unsigned long value.
- If the timer is stopped, the result is 0
- If the timer already elapsed, the result is 0
- Otherwise it is the time to the delay timer finished in milliseconds.

***
#### void printDiag()
Prints Diag information to the serial bus for debugging purposes.

### Preprocessor Macros
The following preprocessor macros can be used to control this implementation

| Name | Value | Meaning
|:-- |:-- |:--
|LSC_DEBUG_APPL ||Inserts Debug Information into the code


