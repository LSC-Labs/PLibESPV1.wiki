# PLibESPV1 
A runtime for ESP/Arduino Devices with helper modules.

Objective is to ease the development of smart devices, based on ESP and Arduino.
This library helps to concentrate on your functionality and offers you a bunch of modules for the web frontend and the device itself.

The idea is, that there are modules that stays isolated, like WiFi, a Web Server and your own logic for the device.
 Normally you call component functions, but 
this can become ugly, as you have to implement all the definitions in single files or to write all code in one huge sketch.
Also, if you remove an component from your code, you have to remove calls to this component, otherwise it wouldn't compile.

This library offers you a main coordinator (application) with a message bus and standard interfaces, so you communicate with other modules and keep it isolated. As a module picks the messages from the bus, you do not need to bother about other components if they are place or not.

A module stays isolated in single files. This makes it much more simpler to develop and even enables the possibility to test them.
As the configuration, the status and the communication follows standard interfaces, you even don't have to know the correct syntax or the internals of a module. 

As an example the WiFi module (CWiFiController):
- The configuration is done via a JSON file, which is managed by the main application object (Appl). Reading, Writing, even the change of the configuration (solved via a html module part, that can be included in your web frontend) is done by the framework.
- Same the status information, the module inserts it's status when the main application is asked for an overall status.
- When the status of the WiFi changes, message will be sent on the Global Message Bus, so other modules, like the Status LED or the MDNS can react on this.
- If you want to know about available other WiFi networks nearby, you can "ask" the WiFi module by sending the message "SCAN_WIFI" as request.
The module will answer with a message containing a JSON object will all found networks, when it finished the scan.
- Additional information on runtime? The module use the logging mechanism of the main application object.

You want to have an Status RGB LED in your device? Simple make an instance of the `CSysStatusLED` and register the module. Immediately you
will get visual information about the WiFi Status and if a shutdown/reboot is in place. By deriving from this class, you can insert your own logic and enhance the behave - no change of your existing code is necessary !


## Architecture
In principle a device needs **modules**, like the WiFi or a MQTT to run your application.
As all of this modules have mostly the same requirements the framework offers it in a standard way. 
- Status of the device
- Configuration of the device
- Communication with other modules internal and external

You don't have
to worry about how handle them in detail, the library supports you with defaults and standard interfaces.
> it is NOT necessary to implement all of them, only which are suitable to your solution.

## General Library
The runtime supports you with security functions, handle JSON (Arduino JSON) object and helps you with debugging macros and other functionalities.
Most functionality is encapsulated in "Modules" (Standards and your own modules) and they are managed by the framework.

## Module Function

Each module consists of two (optional) main parts:
- A html frontend page to configure or show the status of your module.
- A runtime part on the device, that handles the functionality.

### Module Frontend
The frontend is a html partial page with your functionality and offers:
- Usage your element id's without conflicting with other module pages.
- Coding the page in html / javascript without touching the main html logic.
- Page code is isolated in single files, to avoid touching the standard runtime.
- Insert menu entries in the main menu by simple declaration.
- Usage of reusable SVG icons without wasting space.
- Multilinguale support (i18n).
- Automatic handling of config data - mostly in html declaration.
- Possibility to write a own page handler in javascript for your module page by overwriting needed functions.
- Authorization context, already in html with declaration (without writing code).
- Availability of standard components like save button (authenticated).
- Subset of Bootstrap css with optimized space usage to be used in offline situations.

### Module Runtime
- Interface to read configuration
- Interface to write configuration
- Interface to offer the current status
- Message bus to get and send information from and to standard and other modules




