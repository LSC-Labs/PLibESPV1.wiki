# PLibESPV1

- [Home](Home)
- [Getting Started](GettingStarted)
- [Architecture](Architecture)

## Framework

- [Application (Appl)](Application)
- [The message bus](MessageBus)
- [Interfaces](Interfaces)
  - [IConfigHandler](Interfaces#iconfighandler)
  - [IStatusHandler](Interfaces#istatushandler)
  - [IMsgEventReceiver](MessageBus#imsgeventreceiver)
  - [IModule / ApplModule](Interfaces#imodule-and-applmodule)
- [JsonNode](JsonNode) - JSON handling
- [Logging](Logging)

## Network Modules

- [WiFi Controller](WiFiController) - Access point / station
- [Web Server](WebServer) - HTTP, REST, OTA
- [WebSocket](WebSocket) - Commands from the frontend
- [MQTT Controller](MQTTController) - MQTT client, Home Assistant
- [mDNS Controller](MDNSController) - `<name>.local`
- [NTP Handler](NTPHandler) - Time

## Device Modules

- [Battery](BatteryMeasure) - Battery status
- [Button](Button) - Button control
- [Light Switch](LightSwitch) - Control a light / LED
- [RGB LED / Status LED](RGBLed) - RGB LED, system status LED

## Runtime Functions / Classes

- [Pin Controller](PinController) - Input/Output pin control
- [Simple Delay](SimpleDelay) - Delay counter
- [File System](FileSystem) - File I/O
- [Security](Security) - AES, access tokens
- [Development Helper](DevelopmentHelper) - Macros

## Frontend

- [Web Frontend](WebFrontend) - Pages, build, sync
