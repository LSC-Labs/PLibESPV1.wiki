# :gear: CNTPHandler

> Synchronizes the system time with an NTP server, as soon as the device is connected to a WiFi network
> (station mode). After the synchronisation the time functions of [`Appl`](Application#time-functions)
> (`getISODateTime()`, ...) return the local time.

```cpp
#include <NTPHandler.h>

CNTPHandler oNTP("ntp");    // registers itself as module "ntp"
```

or

```cpp
CNTPHandler oNTP;
// setup(): Appl.registerModule("ntp", &oNTP);
```

SNTP is started once on `MSG_WIFI_CONNECTED` in station mode, if enabled. The time zone is a POSIX TZ string;
a changed server or time zone is applied after a reboot.

## Members

| Member | Description |
| --- | --- |
| `CNTPHandler(const char *pszAutoRegisterName = nullptr)` | Create - and register as module, if a name is given. |
| `void setup()` | Start SNTP (once, only if enabled) - called automatically on `MSG_WIFI_CONNECTED`. |
| `bool hasValidTime()` | `true` after the first successful synchronisation. |
| `time_t getNativeTime()` | Current time (seconds since epoch, UTC). |
| `const char * getISODateTime()` | Local time as `YYYY-MM-DDTHH:MM:SS`. |

## Configuration fields

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | bool | `true` | NTP is enabled |
| `server` | string | `"pool.ntp.org"` | NTP server |
| `tz` | string | `"CET-1CEST,M3.5.0/02,M10.5.0/03"` | POSIX time zone string (default: Central Europe) |

## Status information

| Key | Type | Description |
| --- | --- | --- |
| `enabled` | bool | NTP is enabled |
| `valid` | bool | The time is synchronized (`false`: 1970...) |
| `iso` | string | Local date and time (ISO 8601) |
| `dt` | string | Seconds since epoch (UTC) |
| `dow` | string | Day of week (1 = Monday ... 7 = Sunday) |
| `week` | string | ISO 8601 week number |
