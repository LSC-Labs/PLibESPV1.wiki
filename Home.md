# PLibESPV1 
A runtime for ESP/Arduino Devices with helper modules.

Objective is to ease the development of smart devices, based on ESP and Arduino.
This library helps to concentrate on your functionality and offers you a bunch of modules for the web frontend and on the device itself.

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




