# :gear: CMDNSController

> Starts the mDNS responder (Apple Bonjour / Avahi), so the device is reachable as `http://<devicename>.local`.

The controller listens on the message bus and starts / stops the responder with the WiFi state.
The HTTP service (port 80) is advertised. The hostname is the device name of [`Appl`](Application) - invalid characters
are replaced by `-`.

```cpp
#include <MDNSController.h>

CMDNSController oMDNS("mdns");    // registers itself on the message bus with this name
```

or

```cpp
CMDNSController oMDNS;
// setup(): Appl.MsgBus.registerEventReceiver(&oMDNS, "mdns");
```

## Messages (received)

| Message | Description |
| --- | --- |
| `MSG_WIFI_CONNECTED` | (Re)starts the responder - station and access point mode |
| `MSG_WIFI_STARTING` / `MSG_WIFI_DISABLING` | Stops the responder |
| `MSG_APPL_LOOP` | Updates a running responder (ESP8266) |

## Members

| Member | Description |
| --- | --- |
| `CMDNSController()` | Create without registration. |
| `CMDNSController(const char *pszAutoregisterName)` | Create and register on `Appl.MsgBus`. |
| `bool begin(const char *pszHostname = nullptr)` | Start the responder (`nullptr` = device name). |
| `void end()` | Stop the responder. |
| `bool isRunning()` | `true`, if the responder was started successfully. |
| `static String toHostLabel(const String &strName)` | Convert a name into a valid mDNS host label (a-z, 0-9, `-`, max. 63 characters). |

> The module has no configuration and no status.
