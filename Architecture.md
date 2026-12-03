# Architecture

The framework operates on modules that are selected in the build process of the project.
A module covers everything it needs to operate and has only dependencies to the framework, not to other modules.

- A framework [message bus](MessageBus) offers communication between the modules
- A configuration interface ([IConfigHandler](Interfaces#iconfighandler)) offers reading and writing module settings
- A status interface ([IStatusHandler](Interfaces#istatushandler)) offers status information about a module

A unique `moduleID` (the name used at registration) ensures the correct assignment of configuration and status data.
It becomes the name of the JSON section in the configuration file and in the status.

```text
 config.json / status                 Appl (CAppl)                        Modules
 {                                 +----------------+
   "devicename": "...",            | ConfigHandler  |---- "wifi" ---> CWiFiController
   "wifi": { ... },       <------> | StatusHandler  |---- "mqtt" ---> CMQTTController
   "mqtt": { ... },                | MsgBus         |---- "web"  ---> CWebServer
   "cfg":  { ... }                 | Log / Config   |---- "my"   ---> your module
 }                                 +----------------+
```

## Device startup

At device startup the modules are composed. Each module is

- registered to get/set the configuration (as a configuration handler) with a `moduleID`
- registered to query status information (as a status handler) with a `moduleID`
- registered on the message bus, if interaction with the framework or other modules is needed

All three registrations are done in one call with `Appl.registerModule("id", &oModule)` for modules implementing
[IModule](Interfaces#imodule-and-applmodule). See [Getting Started](GettingStarted) for a complete `setup()`.

The startup sequence sends these messages on the bus:

| Message | Sent by | Meaning |
| --- | --- | --- |
| `MSG_APPL_STARTING` | `Appl.init()` | Application starts - prepare, if needed |
| `MSG_APPL_INITIALIZED` | `Appl.init()` | Application has been initialized |
| `MSG_APPL_STARTED` | `Appl.start()` | Setup is finished, all modules are in place |

## Device runtime (loop)

The framework and the modules need to be called on a regular interval, so they can process.
The framework dispatch function `Appl.dispatch()`

1. delivers events that were queued by other contexts (async web server, WebSocket, MQTT callbacks),
2. sends `MSG_APPL_LOOP` to all modules registered on the message bus
   (modules derived from [ApplModule](Interfaces#imodule-and-applmodule) get their `dispatch()` called),
3. rebuilds the status snapshots for async callers if requested.

```cpp
void loop() {
    Appl.dispatch();
}
```

Read the module documentation to see if it is necessary to call a module explicitly on a regular base.

## Threading model

ESP8266 and ESP32 run the network callbacks (AsyncTCP, AsyncWebServer, AsyncMqttClient) in another context than
the Arduino `loop()`. The framework protects the modules from this:

- **Message bus receivers are always called in the loop context.** Events from other contexts are queued and
  delivered by `Appl.dispatch()` - see [MessageBus](MessageBus#events-from-other-contexts).
- **Logging** from other contexts is queued as well, the log writers run in the loop.
- **Status and system status** for web requests are taken from snapshots (`Appl.getStatusSnapshot()`,
  `Appl.getSystemStatusSnapshot()`), which are built in the loop.
- The WebSocket, MQTT and web server modules store incoming data in queues and process them in the loop.

> Write your module code for the loop context. If you implement own async callbacks, only store data / set flags
> there and do the work in `dispatch()`.

## Shutdown / reboot

A reboot is requested by sending `MSG_REBOOT_REQUEST` (payload: a text with the source, i.e. `"Button"`).
`Appl` sends `MSG_APPL_SHUTDOWN` to all modules, so they can close connections. A module may veto the shutdown
by returning `EVENT_MSG_RESULT_STOP_PROCESSING`. The source of the reboot is shown as reset reason after the restart.

## Frontend (web page) start

The runtime uses the `index.html` and the framework script `_runtime.js`, which loads all frontend pages from
`_pages.html` into the "available pages container".

- The module id is used to address the page in the format "`$(moduleID)`Page", i.e. `WiFiPage`.
- The menu structure of the frontend is created from the `data-menu` declarations of the pages.
- `id` attributes are moved to `data-id` attributes, so they do not conflict.
- The frontend connects to the device with a [WebSocket](WebSocket) (`/ws`) to read the status and configuration.

## Frontend (web page) select

When a page is selected, a PageHandler instance loads the page into the main view of the frontend by:

- copying `data-id` attributes to `id`
- generating elements from templates
- translating the page into the current language
- inserting the module configuration values
- enabling / disabling parts depending on the authentication state
- enabling / disabling parts depending on the module configuration

The PageHandler is an instance of `CPageHandler` (default) or a derived handler, if defined by the module.

When the user changes the page, the current view page is "destroyed" and removed.

See [Web Frontend](WebFrontend) for building and including pages.
