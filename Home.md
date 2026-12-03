# PLibESPV1

A runtime for ESP8266 / ESP32 devices (Arduino framework) with ready-to-use modules and a web frontend.

The objective is to ease the development of smart devices. The library takes care of the "boring" parts - WiFi setup,
configuration, status, web GUI, MQTT, firmware update - so you can concentrate on the functionality of your device.

> New here? Start with [Getting Started](GettingStarted).

## The idea

Modules stay **isolated**. Normally you call functions of other components directly - this becomes ugly, as you have to
know all definitions, and if you remove a component, you have to remove all calls to it, otherwise your code doesn't compile.

This library offers a main coordinator - the global application object [`Appl`](Application) - with a
[message bus](MessageBus) and standard [interfaces](Interfaces). Modules communicate via the message bus and do not need to
know if other modules are in place or not.

As an example the WiFi module ([CWiFiController](WiFiController)):

- The configuration is stored in a JSON file, managed by `Appl`. Reading, writing and changing the configuration
  (with the WiFi page of the web frontend) is done by the framework.
- The module inserts its status when `Appl` is asked for the overall status.
- When the WiFi state changes, messages are sent on the message bus, so other modules - like the
  [status LED](RGBLed#csysstatusled), [mDNS](MDNSController), [NTP](NTPHandler) or the [web server](WebServer) - can react.
- To get a list of WiFi networks nearby, send `MSG_WIFI_SCAN` on the bus. The module answers with `MSG_WIFI_SCAN_RESULT`.
- Runtime information is written with the logging mechanism of `Appl`.

Want an RGB status LED? Create an instance of [`CSysStatusLed`](RGBLed#csysstatusled) and register it on the message bus -
it shows the WiFi state, firmware updates and pending reboots. Derive from the class to change the behavior,
no change of your existing code is necessary.

## Features

- WiFi access point with captive portal for the initial setup, station mode with fallback
- Web frontend (admin GUI) with multi-language support, authentication, backup/restore and firmware update (OTA)
- WebSocket and REST API
- MQTT client with heartbeat, command topics and Home Assistant auto discovery
- mDNS (`<devicename>.local`) and NTP time
- Helper modules: buttons, LEDs (blink/wave/PWM), RGB LEDs, battery measurement, delays
- Own lightweight JSON implementation ([JsonNode](JsonNode)), security helpers (AES, access tokens)
- Works on ESP8266 and ESP32 - and parts of the runtime can be tested natively on the host

## Architecture

A device needs **modules** like WiFi or MQTT. All of them have the same requirements, which the framework offers in a
standard way:

- Status of the device / module ([IStatusHandler](Interfaces#istatushandler))
- Configuration of the device / module ([IConfigHandler](Interfaces#iconfighandler))
- Communication with other modules, internal and external ([IMsgEventReceiver](MessageBus#imsgeventreceiver))

> It is NOT necessary to implement all of them, only the ones that are suitable for your module.

See [Architecture](Architecture) for details.

## Modules

Each module consists of two (optional) parts:

- A runtime part on the device, handling the functionality.
- An HTML frontend page to configure or show the status of the module (see [Web Frontend](WebFrontend)).

### Module runtime

- Interface to read and write the configuration
- Interface to offer the current status
- Message bus to get and send information from and to other modules

### Module frontend

The frontend is an HTML partial page and offers:

- Usage of your HTML element ids without conflicts with other pages
- Additional JavaScript for your page without touching the main HTML logic
- Menu entries by simple declaration
- Reusable SVG icons without wasting space
- Multi-language support (i18n)
- Automatic handling of config data - mostly by HTML declaration
- Authorization context by declaration (without writing code)
- Standard components like an (authenticated) save button
- A subset of Bootstrap CSS with optimized size, usable offline

## Where to go from here

The [ESP-ProjectTemplate](https://github.com/LSC-Labs/ESP-ProjectTemplate) uses this library and prepares most of the
environment for you (Visual Studio Code, PlatformIO, build scripts).
