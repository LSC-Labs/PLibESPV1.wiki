# PLibESPV1 
Simple Helper And Runtime For Smart (ESP) Devices!

To ease the development of smart devices, based on ESP and Arduino, this library helps to concentrate on your functionality and offers you a bunch of modules for the web frontend and on the device itself.

## Architecture
The principle is, that a device needs modules, like the WiFi or a MQTT to run your application.
As all of this modules have nearly the same requirements, this framework offers these functionality in a standard way, so you don't have
to worry about how to store or read configuration or to offer your status to global objects.
Each functionality is covered in "Modules" and managed by the framework.

Each module consists of two (optional) main parts:
- A frontend to configure or show the status of your module
- A runtime on the device, that handles the functionality.

### Frontend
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

### Runtime
- C++ Interface to read configuration
- C++ Interface to write configuration
- C++ Interface to offer the current status
- Message bus to get information from standard modules



