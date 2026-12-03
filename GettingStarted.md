# Getting Started

This page shows a typical `main.cpp` of a device, using the standard modules of the library.

> The easiest way to start is the [ESP-ProjectTemplate](https://github.com/LSC-Labs/ESP-ProjectTemplate).
> It contains this library, the build scripts for the web frontend and a prepared `platformio.ini`.

## Minimal device

```cpp
#include <Appl.h>
#include <WiFiController.h>
#include <WebServer.h>
#include <WebSocket.h>
#include <WebRoutes.h>
#include <MQTTController.h>
#include <MDNSController.h>
#include <NTPHandler.h>
#include <SysStatusLed.h>

#define APP_NAME    "MyDevice"
#define APP_VERSION "1.0.0"

CWiFiController oWiFi;
CWebServer      oWebServer(80);
CWebSocket      oWebSocket("/ws");
CMQTTController oMQTT;
CMDNSController oMDNS("mdns");      // registers itself on the message bus
CNTPHandler     oNTP("ntp");        // registers itself as module "ntp"
CSysStatusLed   oStatusLed(D5, D6, D7);

void setup() {
    Serial.begin(115200);

    // 1. Register the modules - the name is the section in config and status
    Appl.registerModule("wifi", &oWiFi);
    Appl.registerModule("web",  &oWebServer);
    Appl.registerModule("mqtt", &oMQTT);
    Appl.MsgBus.registerEventReceiver(&oWebSocket, "ws");
    Appl.MsgBus.registerEventReceiver(&oStatusLed, "statusled");

    // 2. Initialize the application and load the configuration (/config.json)
    Appl.init(APP_NAME, APP_VERSION);
    bool bUseConfigData = Appl.readConfigFrom(JSON_APPL_CONFIG_FILE);

    // 3. Start the services
    oWebServer.addHandler(&oWebSocket);
    registerWebRoutes(oWebServer);       // see WebRoutes.cpp (template)
    oWiFi.startWiFi(bUseConfigData);     // no config => default access point
    oMQTT.setup();

    // 4. Everything is in place - inform all modules (MSG_APPL_STARTED)
    Appl.start();
}

void loop() {
    Appl.dispatch();                     // MSG_APPL_LOOP for all registered modules
}
```

### What happens

| Step | Description |
| --- | --- |
| `registerModule()` | The module becomes a config handler, a status handler and a message bus receiver - see [Application](Application#registering-modules). |
| `init()` | Sets name and version, attaches the serial log writer and sends `MSG_APPL_STARTING` / `MSG_APPL_INITIALIZED`. |
| `readConfigFrom()` | Loads `/config.json` (or `/default.json` if not available), migrates old keys and calls `readConfigFrom()` of every module. Returns `false`, if no configuration could be loaded. |
| `startWiFi(false)` | Starts the default access point (`LSCLabs-xxxxxxxx`) - the web GUI is available at `http://192.168.4.1`. |
| `startWiFi(true)` | Uses the loaded configuration (station or access point mode). |
| `start()` | Sends `MSG_APPL_STARTED` - i.e. the MQTT controller publishes the Home Assistant discovery. |
| `dispatch()` | Delivers queued events, builds status snapshots and sends `MSG_APPL_LOOP`. |

> Modules that are created as **global objects** and register themselves in the constructor (`CMDNSController`,
> `CNTPHandler`) work independently of the construction order - `Appl` is created on first use.

## First start of the device

1. Flash firmware and file system.
2. Connect to the WiFi network `LSCLabs-xxxxxxxx` (the prefix can be changed with `WIFI_DEFAULT_AP_SSID_PREFIX`).
3. The captive portal opens the web GUI. Default login: user `admin`, password `admin` (`DEFAULT_DEVICE_PWD`).
4. Configure the WiFi (station mode), device name and password - save. The device reboots and joins your network.
5. The device is now reachable via `http://<devicename>.local` (mDNS) or its IP address.

## Your own module

```cpp
#include <ApplModule.h>
#include <SimpleDelay.h>

class CMyModule : public ApplModule {
    int          m_nInterval = 10;
    CSimpleDelay m_oDelay    = CSimpleDelay(10000);
    float        m_fValue    = 0;

public:
    // Called on every MSG_APPL_LOOP (Appl.dispatch())
    void dispatch() override {
        if(m_oDelay.isDone()) {
            m_fValue = analogRead(A0) / 10.0;
            m_oDelay.restart();
        }
    }
    void writeConfigTo(JsonNode &oCfg, bool bHideCritical) override {
        oCfg["interval"] = m_nInterval;
    }
    void readConfigFrom(JsonNode &oCfg) override {
        if(oCfg.storeValueIf("interval", &m_nInterval)) m_oDelay.restartWith(m_nInterval * 1000UL);
    }
    void writeStatusTo(JsonNode &oStatus, int nLevel) override {
        oStatus["value"] = m_fValue;
    }
};

CMyModule oMyModule;
// in setup(): Appl.registerModule("my", &oMyModule);
```

See [Interfaces](Interfaces) and [Message Bus](MessageBus) for details.

## Build flags

Most defaults can be changed with build flags in `platformio.ini`, i.e.:

```ini
build_flags =
    '-D WIFI_DEFAULT_AP_SSID_PREFIX="LSC"'
    '-D DEFAULT_DEVICE_NAME="LSC-Device"'
    -D TEMPLATE_PLACEHOLDER=36
```

The flags are listed on the page of each module.
