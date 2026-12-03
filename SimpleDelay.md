# CSimpleDelay

Eases the handling of delays and timers for modules or functions running in loops.
Uses a timestamp to check if a time period has elapsed - does not block the processing.

All calculations use the elapsed time (`millis() - start`), so they stay correct when `millis()` overflows
(every ~49.7 days).

## Sample

```cpp
#include <SimpleDelay.h>

CSimpleDelay oDelay1;                 // not running, no delay time
CSimpleDelay oDelay2(2000);           // 2 seconds - starts immediately

void loop() {
    if(oDelay2.isDone()) {
        doSomething();
        oDelay2.restart();            // or next() for a constant interval
    }
}
```

***

## Constructors

| Constructor | Description |
| --- | --- |
| `CSimpleDelay()` | Creates an inactive delay without delay time. |
| `CSimpleDelay(unsigned long ulDelayMillis)` | Creates the delay and starts it immediately. |

## Members

### start

`CSimpleDelay * start(unsigned long ulDelayMillis, bool bStartNow = true)`
> Starts the delay countdown.

| Argument | Type | Meaning |
| --- | --- | --- |
| ulDelayMillis | unsigned long | New delay time in milliseconds. If `0`, the previous delay time is used. |
| bStartNow | bool | `true` (default): the delay runs from now. `false`: only the delay time is set, the delay is not running (`isDone()` is `false` until `restart()` - or `setExpired()` for an immediate first run). |

Returns the object itself.

***

### restart

`unsigned long restart()`
> Restarts the delay with the current delay time. Returns the end time (millis value, may wrap around).

***

### restartWith

`unsigned long restartWith(unsigned long ulDelayMillis)`
> Sets the delay time exactly (also `0`) and restarts the delay now. Returns the end time.

***

### next

`unsigned long next()`
> Advances to the next period without resetting the start time to now. Keeps a constant interval, even if the check
> is late. Missed periods are skipped (not caught up). Returns the end time of the current period.

***

### setDelay / getDelay

`void setDelay(unsigned long ulDelayMillis)`
> Sets the delay time exactly (also `0` - unlike `start()`). The running state is kept.

`unsigned long getDelay()`
> Returns the delay time in milliseconds.

***

### stop

`void stop()`
> Stops the delay. The delay time is kept for `restart()`.

***

### reset

`void reset()`
> Stops the delay and clears the delay time. To reuse the delay, set a new delay time.

***

### isActive

`bool isActive()`
> `true`, if the delay is running.

***

### isDone

`bool isDone()`
> `true`, if the delay time has elapsed or the delay was set expired with `setExpired()`.
> If the delay is not running, the result is `false`.

***

### setExpired / isExpired

`void setExpired()`
> Marks the delay as expired - `isDone()` returns `true` without changing the start time.
> Useful to force an immediate first run.

`bool isExpired()`
> `true`, if the delay was set expired explicitly with `setExpired()` (not if the time has elapsed).

***

### getElapsed

`unsigned long getElapsed()`
> Elapsed time since the start in milliseconds. `0`, if the delay is not running.

***

### getRemaining

`unsigned long getRemaining()`
> Remaining time until the delay is done in milliseconds.
> `0`, if the delay is not running or already elapsed.

***

### printDiag

`void printDiag()`
> Prints start, delay, elapsed and remaining time to Serial.

***

### setTimeSource

`static void setTimeSource(TTimeSource fnTimeSource)`
> Replaces the time source (default `millis()`) - used for tests. `nullptr` restores `millis()`.

```cpp
static unsigned long s_ulFakeTime = 0;
CSimpleDelay::setTimeSource([]() { return s_ulFakeTime; });
```
