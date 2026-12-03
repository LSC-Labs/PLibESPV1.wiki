# :gear: CAppl - the Application

`Appl` is the global instance of `CAppl` and the central hub of the framework. It owns

- the [message bus](MessageBus) (`Appl.MsgBus`)
- the logger (`Appl.Log`) - see [Logging](Logging)
- a variable table for application values (`Appl.Config`)
- the list of registered config handlers and status handlers

```cpp
#include <Appl.h>
```

`Appl` is created on first use (like `std::cout`). Global modules that register themselves in their constructor
work independently of the construction order of the source files.

## Registering modules

`void registerModule(const char *pszModuleName, IModule *pModule)`
> Registers a module as config handler, status handler and message bus receiver in one call.
> `pszModuleName` becomes the section name in the configuration and status.
> If `pszModuleName` is `nullptr`, the module is only registered on the message bus.

The registrations can also be done separately:

| Function | Description |
| --- | --- |
| `bool addConfigHandler(const char *pszName, IConfigHandler *pHandler, bool bForceInclude = false)` | Registers a config handler for section `pszName`. |
| `bool addStatusHandler(const char *pszName, IStatusHandler *pHandler)` | Registers a status handler for section `pszName`. |
| `void MsgBus.registerEventReceiver(IMsgEventReceiver *pReceiver, const char *pszName = nullptr)` | Registers a receiver on the message bus. The name is used for diagnostics. |
| `void removeConfigHandler(IConfigHandler *)` / `void removeStatusHandler(IStatusHandler *)` | Removes a handler. |
| `IConfigHandler * getConfigHandler(const char *pszName)` / `IStatusHandler * getStatusHandler(const char *pszName)` | Gets a handler by its name. |

Rules of the registration:

- A name can be registered only once - the first registration wins (`false` is returned for a second handler).
- A handler may be registered under several names.
- A handler that is destroyed removes itself automatically from all lists.
- Handlers can be added / removed while the lists are processed.

## Lifecycle

| Function | Description |
| --- | --- |
| `void init(const char *pszAppName, const char *pszAppVersion)` | Sets `AppName` / `AppVersion`, attaches the serial log writer (if `logToSerial`) and sends `MSG_APPL_STARTING` and `MSG_APPL_INITIALIZED`. |
| `void start(void *pData = nullptr, int nType = 0)` | Sends `MSG_APPL_STARTED` - call at the end of `setup()`. |
| `void dispatch(int nMsgType = 0, const void *pMsg = nullptr)` | Call in `loop()`. Delivers queued events, sends `MSG_APPL_LOOP` and builds the status snapshots. |
| `void reboot(int nDelayMillis = 2000, bool bForce = false)` | Sends `MSG_APPL_SHUTDOWN` and restarts the ESP, if no module objects (or `bForce`). Prefer sending `MSG_REBOOT_REQUEST` on the bus. |
| `void sayHello()` | Prints a short banner to Serial. |
| `void printDiag()` | Prints flash / heap diagnostics and verifies the flash size configuration. |

## Configuration

The configuration is stored as JSON file in the file system (default `/config.json`).
Each registered config handler gets its own section, named by the module name.

| Function | Description |
| --- | --- |
| `bool readConfigFrom(const char *pszFileName = nullptr)` | Loads the file (`nullptr` = `JSON_APPL_CONFIG_FILE`). If it does not exist, `JSON_CONFIG_DEFAULT_FILE` (`/default.json`) is used. Calls `migrateConfig()` and then `readConfigFrom()` of all handlers. Returns `true`, if a file was loaded. |
| `void readConfigFrom(JsonNode &oNode)` | Reads the settings from a JSON node (i.e. the payload of the WebSocket command `saveconfig`). |
| `bool saveConfig(const char *pszFileName = JSON_APPL_CONFIG_FILE)` | Saves the configuration. The existing file is loaded first, so unknown keys are kept. A timestamp `TS` is added. |
| `void writeConfigTo(JsonNode &oNode, bool bHideCritical)` | Writes the complete configuration. With `bHideCritical` passwords are masked. |
| `void migrateConfig(JsonNode &oDoc)` | Migrates legacy keys (`web/httpPasswd` => `devicepwd`, `wifi/hostname` => `devicename`) and calls `migrateConfig()` of all handlers. |

> If the configuration file exists but is not valid JSON, an error is logged and the defaults are used.

### Application settings (root of the configuration)

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `devicename` | string | `DEFAULT_DEVICE_NAME` | Name of the device - used as hostname (WiFi, mDNS) and in Home Assistant. |
| `devicepwd` | string | `DEFAULT_DEVICE_PWD` | Password of the device (web login, WebSocket auth). Hidden as `********`. An empty value or the mask keeps the current password. |
| `logToSerial` | bool | `true` | Write log entries to the serial port. |
| `traceMode` | bool | `false` | Trace mode. |
| `cfg` | object | | Values of the variable table `Appl.Config`. |
| `TS` | string | | Timestamp of the last save (written by `saveConfig()`). |

Device name and password are also available by code:
`getDeviceName()`, `setDeviceName()`, `getDevicePwd()`, `setDevicePwd()`.

### Variable table (`Appl.Config`)

`Appl.Config` is a `CVarTable` - a simple key/value store for application settings that do not need an own module.
It is stored in the section `cfg` of the configuration.

```cpp
Appl.Config.set("interval", 60);
Appl.Config.set("apikey", "secret")->setCriticalVar(true);   // masked in public config
int nInterval = Appl.Config.getIntValue("interval", 30);
bool bActive  = Appl.Config.getBoolValue("active", false);
const char *pszKey = Appl.Config.getValue("apikey", "");
```

Names are not case sensitive (default). Values can be set as string, int, unsigned long or bool.

## Status

The status is a JSON object with the application values and a section for every registered status handler.

```json
{
  "now": 123456, "prog_name": "MyDevice", "prog_version": "1.0.0",
  "uptime": "00:02:03", "starttime": 120, "datetime": "2026-12-03T10:15:00",
  "wifi": { ... }, "mqtt": { ... }, "web": { ... }
}
```

| Function | Context | Description |
| --- | --- | --- |
| `JsonNode * getStatus(int nLevel = STATUS_LEVEL_INFO)` | loop | Builds the status into an internal node (kept until the next call - uses heap!). |
| `const char * getStatusAsText(int nLevel = STATUS_LEVEL_INFO)` | loop | Status as JSON text (internal buffer). |
| `JsonNode * getState()` / `const char * getStateAsText()` | loop | Compact state (`STATUS_LEVEL_STATE`), i.e. to be published. |
| `String getStatusSnapshot()` | any | Copy of the status - **use this in async callbacks** (web server handlers). |
| `String getSystemStatusSnapshot()` | any | Copy of the system status - see below. |
| `void writeStatusTo(JsonNode &oNode, int nLevel)` | loop | Writes the status into your own node. |
| `void writeSystemStatusTo(JsonNode &oNode)` | loop | Writes the system diagnostics (chip, heap, flash, file system). |

### Status levels

The level tells a status handler how much information is requested.

| Define | Value | Usage |
| --- | --- | --- |
| `STATUS_LEVEL_VERBOSE` | 9 | All known diagnostic information |
| `STATUS_LEVEL_INFO` | 5 | Default level (frontend, heartbeat) |
| `STATUS_LEVEL_STATE` | 3 | State of the device (to be published) |
| `STATUS_LEVEL_MIN` | 0 | Minimized level - only prio 1 infos |

### System status

The system status (`CSysStatus`) is not part of the normal status, as reading it is expensive.
It is available with the WebSocket command `getsysstatus` and the REST route `/apiV1/sysstatus`.

| Key | Description |
| --- | --- |
| `full_ver` | SDK version |
| `chip_id`, `chip_model` | Chip id (hex) and model |
| `reset_reason` | Reason of the last reset - including the source of a requested restart or crash information |
| `cpu_clock` | CPU frequency in MHz |
| `flash_size`, `flash_real_size` | Configured and real flash size |
| `heap_free`, `heap_max`, `heap_max_block`, `heap_frag`, `heap_min` | Heap information (`heap_min` = minimum since start) |
| `sketch_size`, `sketch_free_size` | Firmware size and free space for an OTA update |
| `fs_total`, `fs_used` | File system size and usage |
| `flash_chip_id`, `psram_free` | Only with `STATUS_LEVEL_VERBOSE` |

## Time functions

| Function | Description |
| --- | --- |
| `time_t getNativeTime()` | System time |
| `const char * getUpTime()` | Uptime as `HH:MM:SS` |
| `const char * getISODateTime()` | Local date/time as `YYYY-MM-DDTHH:MM:SS` |
| `const char * getISODate()` / `getISOTime()` | Date / time part |
| `const char * getDeviceID()` | Unique chip id |

> The time is only valid after a synchronisation with the [NTP Handler](NTPHandler).

## Preprocessor definitions

| Definition | Default | Description |
| --- | --- | --- |
| `JSON_APPL_CONFIG_FILE` | `"/config.json"` | Configuration file |
| `JSON_CONFIG_DEFAULT_FILE` | `"/default.json"` | Used, if the configuration file does not exist |
| `DEFAULT_DEVICE_NAME` | `"LSC-Device"` | Default device name |
| `DEFAULT_DEVICE_PWD` | `"admin"` | Default device password |
| `HIDDEN_PASSWORD_MASK` | `"********"` | Placeholder for hidden passwords |
| `APPL_STATUS_SNAPSHOT_INTERVAL` | `1000` | Min. ms between two status snapshots |
| `APPL_STATUS_SNAPSHOT_MAX_AGE` | `30000` | A snapshot older than this is rebuilt without request |
| `APPL_SYSSTATUS_SNAPSHOT_INTERVAL` | `1000` | Min. ms between two system status snapshots |
| `NO_LOGGING` | | Removes all `ApplLog...` macros |
| `TRACE` | | Enables the `ApplLogTrace...` macros |
| `DEBUG_LSC_FRONTEND` | | Debug mode of the HTML frontend (`DebugMode` in status) |
