# :gear: CWiFiController

> The WiFi controller offers a WiFi access point for the initial setup and a WiFi client (station) mode to operate
> inside existing networks.

- Access point mode - for the initial setup and/or a standalone solution
- Station mode to join an existing network (DHCP or static IP, optional fixed BSSID)
- Fallback to access point mode, if the station can not connect
- Automatic reconnect with retry delay
- Asynchronous WiFi scan via the message bus
- Configuration via [IConfigHandler](Interfaces#iconfighandler), editable in the web GUI
- Status via [IStatusHandler](Interfaces#istatushandler)
- [Home Assistant](MQTTController#home-assistant) sensor for the signal strength (RSSI)

The hostname is taken from the device name of [`Appl`](Application#application-settings-root-of-the-configuration)
(invalid characters are replaced).

## Setup

```cpp
#include <WiFiController.h>

CWiFiController oWiFi;

void setup() {
    // Register as module "wifi" (config, status and message bus)
    Appl.registerModule("wifi", &oWiFi);

    Appl.init(APP_NAME, APP_VERSION);
    bool bUseConfigData = Appl.readConfigFrom(JSON_APPL_CONFIG_FILE);

    // Start with the configuration - or the default access point, if no configuration is available
    oWiFi.startWiFi(bUseConfigData);
}

void loop() {
    Appl.dispatch();    // scan results and reconnects are processed on MSG_APPL_LOOP
}
```

To show the RSSI in Home Assistant, register the controller at the MQTT controller:
`oMQTT.registerHomeAssistantComponent("wifi", &oWiFi);`

## Members

`void startWiFi(bool bUseConfigData)`
> Starts the WiFi.
> - `false`: starts the default access point (SSID `<WIFI_DEFAULT_AP_SSID_PREFIX>-xxxxxxxx`, open, `192.168.4.1`).
> - `true`: uses the configuration - access point or station mode. If the station can not connect, the access point
>   is started if `fallback` is set (ESP8266: also on a wrong password). Otherwise a reconnect is scheduled
>   every 20 seconds.

`bool startAccessPoint(bool bUseConfigData)`
> Starts the access point mode. If the configured access point can not be started, the default access point is started,
> so the device stays reachable. Returns `true`, if the access point is active.

`bool restartIfNeeded()`
> Executes a scheduled reconnect - called automatically on `MSG_APPL_LOOP`. Returns `true`, if WiFi is connected.

`void scanWiFi()`
> Starts an asynchronous scan (including hidden networks). The result is sent with `MSG_WIFI_SCAN_RESULT`.

`void writeStatusToLog()`
> Writes the current WiFi status to the application log.

`static String getDefaultSSIDofAP()`
> The default SSID of the access point: prefix and the last 4 bytes of the MAC address.

`WiFiStatus Status`
> Public status structure (`isWiFiConnected`, `isInAccessPointMode`, `isInStationMode`, `wifiStatus`,
> `startTimeInMillis`, `stopTimeInMillis`, `restartTimeInMillis`, `nRetryConnectCounter`).

## Messages

### Sent on the message bus

| Message | pMessage | nMsgInfo | Description |
| --- | --- | --- | --- |
| `MSG_WIFI_STARTING` | - | `WIFI_ACCESS_POINT_MODE` | Access point will be started |
| `MSG_WIFI_CONNECTED` | - | `WIFI_ACCESS_POINT_MODE` | Access point is up and running |
| `MSG_WIFI_STARTING` | - | `WIFI_STATION_MODE` | Trying to join the WiFi network |
| `MSG_WIFI_CONNECTED` | - | `WIFI_STATION_MODE` | WiFi network joined |
| `MSG_WIFI_ERROR` | - | `wl_status_t` | The WiFi error code |
| `MSG_WIFI_DISABLING` | - | 0 | The WiFi will be disabled |
| `MSG_WIFI_DISABLED` | - | 0 | The WiFi is disabled now |
| `MSG_WIFI_SCAN_RESULT` | `JsonNode *` | 0 | Result of a scan (answer to `MSG_WIFI_SCAN`) - forwarded to the frontend by the [WebSocket](WebSocket) |

### Received from the message bus

| Message | Description |
| --- | --- |
| `MSG_WIFI_SCAN` | Scan for WiFi networks. The result is sent with `MSG_WIFI_SCAN_RESULT`. |
| `MSG_APPL_LOOP` | Polls the scan result and executes scheduled reconnects. |

## Configuration fields

Section: the module name, i.e. `wifi`.

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `ap_mode` | bool | `true` | Access point mode (`true`) or station mode (`false`) |
| `fallback` | bool | `false` | Fall back to access point mode, if the station can not connect |
| `ap_ssid` | string | default SSID | SSID of the access point |
| `ap_pwd` | string | `""` | Password of the access point (hidden as `********`) |
| `ap_hide` | bool | `false` | Hide the access point SSID |
| `ap_channel` | int | 6 | Channel of the access point (1 - 13) |
| `ap_ipaddress` | string (ip) | `192.168.4.1` | IP address of the access point |
| `ap_subnet` | string (ip) | `255.255.255.0` | Subnet mask of the access point network |
| `ssid` | string | | SSID of the network to join |
| `wifi_pwd` | string | | Password of the network to join (hidden as `********`) |
| `bssid` | string (mac) | | MAC address of the access point to use (`aa:bb:cc:dd:ee:ff`) - empty = any |
| `dhcp` | bool | `true` | Use DHCP (`true`) or static addresses (`false`) |
| `phymode` | string | `"n"` | PHY mode in station mode: `"n"`, `"g"` or `"b"` (ESP8266 only) |
| `ipaddress` | string (ip) | | Static IP address |
| `subnet` | string (ip) | | Static subnet mask |
| `gwip` | string (ip) | | Static gateway |
| `dnsip` | string (ip) | | Static DNS server |

> The hostname is no longer part of the WiFi configuration - it is the `devicename` of the application.
> An old `wifi/hostname` is migrated automatically.

## Status information

| Key | Type | Description |
| --- | --- | --- |
| `accesspoint` | bool | Device is in access point mode |
| `stationmode` | bool | Device is in station mode |
| `isConnected` | bool | Device is connected (station mode: live state) |
| `startTime` | unsigned long | Start time (millis) |
| `stopTime` | unsigned long | Stopped since (millis) |
| `restartTime` | unsigned long | Time of the next scheduled reconnect (millis) |
| `onlineTime` | unsigned long | Online time in milliseconds |
| `ssid` | string | Current SSID (access point and station mode) |
| `mac` | string (mac) | MAC address of the device |
| `dns` | string (ip) | DNS address (station mode only) |
| `ip` | string (ip) | Current IP address |
| `gateway` | string (ip) | Current gateway address |
| `netmask` | string (ip) | Current net mask |
| `hostname` | string | Current hostname |
| `phymode` | string | Current PHY mode (ESP8266 only) |
| `rssi` | int | Signal strength in dBm (only when connected in station mode) |

## Preprocessor definitions

| Definition | Default | Description |
| --- | --- | --- |
| `WIFI_DEFAULT_AP_SSID_PREFIX` | `"LSCLabs"` | Prefix of the default access point SSID. Keep it short - an SSID has max. 32 characters. |
| `WIFI_MODULE_DEFAULT_AP_IP` | `IPAddress(192,168,4,1)` | Default IP of the access point |
| `WIFI_MODULE_DEFAULT_AP_SUBNET` | `IPAddress(255,255,255,0)` | Default subnet of the access point |
| `WIFI_DEFAULT_PHY_MODE` | `"n"` | Default PHY mode (ESP8266). `"g"` avoids crashes in the ESP8266 SDK with some routers changing their 11n parameters. |
| `WIFI_HIDDEN_PASSWORD` | `HIDDEN_PASSWORD_MASK` | Placeholder for passwords |

## Web GUI page

> To use, include the page `WiFi` from the library into your project (see [Web Frontend](WebFrontend)).

<img width="819" height="525" alt="WiFi-Screen" src="https://github.com/user-attachments/assets/b0ddd0d0-250b-435a-bd98-7f8d96396af0" />
