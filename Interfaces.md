# Interfaces

The runtime offers interfaces to ease the development of your modules:

* [IConfigHandler](#iconfighandler) - Read and write the configuration of your module
* [IStatusHandler](#istatushandler) - Report the status of your module
* [IMsgEventReceiver](MessageBus#imsgeventreceiver) - Receive messages from other components and modules
* [IModule and ApplModule](#imodule-and-applmodule) - All of the above in one class
* [IHomeAssistantComponent](MQTTController#home-assistant) - Insert your module into the Home Assistant discovery

All interfaces use [JsonNode](JsonNode) (`CJsonNode`) - the lightweight JSON implementation of the library.

> A handler that is destroyed removes itself automatically from all lists it is registered in.

***

## IConfigHandler

> Implement this interface to participate in the global config load sequence at boot time, a user config restore,
> the persistent save of the configuration or a user backup job.

```cpp
#include <ConfigHandler.h>
```

### Members

`void writeConfigTo(JsonNode &oCfgNode, bool bHideCritical)`
> Write the configuration of the module.

| Argument | Type | Description |
| --- | --- | --- |
| oCfgNode | JsonNode & | Write your configuration data into this node (your section). |
| bHideCritical | bool | If `true`, do not write critical information like passwords, use a placeholder instead. The data will be used in public context (i.e. the web frontend). If `false`, write the real values - the result is used for the config file and backups. |

`void readConfigFrom(JsonNode &oCfgNode)`
> Read the configuration from the JSON node and use it in your module.

| Argument | Type | Description |
| --- | --- | --- |
| oCfgNode | JsonNode & | Your configuration section. |

`virtual bool hasConfigValues()` *(optional)*
> Return `false`, if the section should not be created because there are no values to store. Default: `true`.

`virtual void migrateConfig(JsonNode &oCfgDoc, JsonNode &oCfgNode)` *(optional)*
> Called after the configuration file was loaded and **before** `readConfigFrom()`.
> Use it to migrate the configuration to a new version: pull information from the old location and delete
> obsolete keys.

| Argument | Type | Description |
| --- | --- | --- |
| oCfgDoc | JsonNode & | The complete configuration (root). |
| oCfgNode | JsonNode & | Your configuration section (if already available). |

### Hints

- Only store a value if it is available in the JSON node, otherwise leave it unchanged.
  Use the `storeValueIf()` functions of [JsonNode](JsonNode#reading-values) - they only change the target
  if the key exists and the value has the right type.
- If `bHideCritical` is `true`, write a placeholder for passwords (i.e. `HIDDEN_PASSWORD_MASK`).
  When reading, ignore the value if it is the placeholder - use `storeValueIfNot()`.
- Validate values (ranges, empty strings) before you use them.

### How to use

```cpp
class CLEDController : public IConfigHandler {
public:
    String ledName;
    String ledPassword;
    int    ledLevel = 100;

    void writeConfigTo(JsonNode &oCfg, bool bHideCritical) override {
        oCfg["name"]     = ledName;
        oCfg["level"]    = ledLevel;
        oCfg["password"] = (const char *) (bHideCritical ? HIDDEN_PASSWORD_MASK : ledPassword.c_str());
    }

    void readConfigFrom(JsonNode &oCfg) override {
        oCfg.storeValueIf("name", ledName);
        oCfg.storeValueIf("level", &ledLevel);
        oCfg.storeValueIfNot("password", ledPassword, HIDDEN_PASSWORD_MASK);
    }
};

CLEDController oLed;
// Appl.addConfigHandler("led", &oLed);
```

### CConfigHandler

`CConfigHandler` is a list of config handlers and an `IConfigHandler` itself - `Appl` is derived from it.
Each registered handler gets the sub node with its name. You can use it to build your own hierarchies.

| Member | Description |
| --- | --- |
| `bool addConfigHandler(const char *pszName, IConfigHandler *pHandler, bool bForceInclude = false)` | Register a handler for section `pszName`. Returns `false`, if the name is used by another handler. |
| `void removeConfigHandler(IConfigHandler *pHandler)` | Remove a handler (all names). |
| `IConfigHandler * getConfigHandler(const char *pszName, int nIdx = 0)` | Get a handler by its name. |
| `void dumpConfigHandler()` | Print the registered handlers to Serial. |

***

## IStatusHandler

> Implement this interface if your module offers status information.
>
> The status is requested by the web frontend, the REST API (`/status`, `/apiV1/status`) and the
> [MQTT heartbeat](MQTTController#topics).

```cpp
#include <StatusHandler.h>
```

`void writeStatusTo(JsonNode &oStatusNode, int nLevel = STATUS_LEVEL_INFO)`
> Write your status into the JSON node.

| Argument | Type | Description |
| --- | --- | --- |
| oStatusNode | JsonNode & | Write your status into this node (your section). |
| nLevel | int | Requested detail level - see [status levels](Application#status-levels). |

`virtual bool hasStatusValues(int nLevel = STATUS_LEVEL_INFO)` *(optional)*
> Return `false`, if you have no data for the requested level - the section is not created then. Default: `true`.

### Hints

- Never write sensitive information into the status (!)
- `writeStatusTo()` is called in the loop context. Keep it fast - do not read sensors here, use cached values.
- Respect the level: write expensive or verbose data only for higher levels.

### How to use

```cpp
class CLEDController : public IStatusHandler {
public:
    String ledName;
    bool   ledOn = false;

    void writeStatusTo(JsonNode &oStatus, int nLevel) override {
        oStatus["on"] = ledOn;
        if(nLevel >= STATUS_LEVEL_INFO) oStatus["name"] = ledName;
    }
};
// Appl.addStatusHandler("led", &oLed);
```

`CStatusHandler` is the list counterpart (like `CConfigHandler`) with `addStatusHandler()`, `removeStatusHandler()`
and `getStatusHandler()`.

***

## IModule and ApplModule

```cpp
#include <ApplModule.h>
```

`IModule` combines `IConfigHandler`, `IStatusHandler` and `IMsgEventReceiver`. A module implementing `IModule` can be
registered with one call:

```cpp
Appl.registerModule("my", &oMyModule);
```

`ApplModule` is an abstract base class implementing `IModule` with a default `receiveEvent()`, which calls the virtual
`dispatch()` on every `MSG_APPL_LOOP`. Override `dispatch()` for your loop logic and implement the config and status
functions.

```cpp
class CMyModule : public ApplModule {
public:
    void dispatch() override { /* called by Appl.dispatch() */ }

    int receiveEvent(const void *pSender, int nMsg, const void *pMessage, int nClass) override {
        int nResult = ApplModule::receiveEvent(pSender, nMsg, pMessage, nClass);  // keeps dispatch()
        if(nMsg == MSG_WIFI_CONNECTED) { /* ... */ }
        return nResult;
    }

    void writeConfigTo(JsonNode &oCfg, bool bHideCritical) override { }
    void readConfigFrom(JsonNode &oCfg) override { }
    void writeStatusTo(JsonNode &oStatus, int nLevel) override { }
};
```

> If you override `receiveEvent()`, call `ApplModule::receiveEvent()`, otherwise `dispatch()` is no longer called.

See [Getting Started](GettingStarted#your-own-module) for a complete example.
