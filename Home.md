# PLibESPV1 
Simple Helper And Runtime For Smart (ESP) Devices!

To ease the development of smart devices, based on ESP and Arduino, this library helps to concentrate on your functionality and offers you a bunch of modules for the web frontend and on the device itself.

## Architecture
In principle a device needs **modules**, like the WiFi or a MQTT to run your application.
As all of this modules have mostly the same requirements and framework offers them in a standard way. 
- Status
- Configuration
- Communication with other modules
You don't have
to worry about how handle them, the library supports you with defaults and standard interfaces.

## General Library
The runtime supports you with security functions, handle JSON (Arduino JSON) object and helps you with debugging macros and other functions.
Each functionality is encapsulated in "Modules" (Standards and your own modules) and they are managed by the framework.

## Function Modules

Each module consists of two (optional) main parts:
- A html frontend page to configure or show the status of your module.
- A runtime part on the device, that handles functionality.

### Module Frontend Support
The frontend is a html partial page for your functionality and offers:
- Usage your element id's without conflicting with other module pages.
- Coding the page in html / javascript without touching the main html logic.
- Page code is isolated in single files, to avoid touching the standard runtime.
- Menu entries in the main menu by simple declaration.
- Usage of reusable SVG icons without wasting space.
- Multilinguale support (i18n).
- Automatic handling of config data - in most cases only in html.
- Possibility to write a own page handler in javascript for your module page by overwriting needed functions.
- Authorization context, already in html without coding.
- Availability of standard components like save button (with auth).
- Subset of Bootstrap css with optimized space usage.

### Module Runtime Support
- Interface to read configuration
- Interface to write configuration
- Interface to offer the current status
- Message bus to get information from standard modules




