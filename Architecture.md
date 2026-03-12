# Architectur
The framework operates on modules that are selected in build process of the project.
The modules covers everything they need to operate and has only dependencies to 
the framework, but not to other modules.

- A Framework message bus offers communication between the modules
- A configuration interface offers reading and writing module settings
- A status interface offers status information about a module

A unique `moduleID` will ensure the correct assignment of configuration and status data

## Device startup

At device startup the modules are composed.
- registered to get/set configuration (as a configuration handler) with a `moduleID`
- registered to query status information (as a status handler) with a `moduleID`
- registered on the message bus, if interaction with the framework or other modules is needed

## Device runtime (loop)
The framework and the modules needs to be called on a regular interval, so they can process.
The framework dispatch function (`Appl.dispatch()`) will inform the
modules, registered on the message bus, to dispatch() if needed.
```
void loop() {
   Appl.dispatch();
}
```
Read the modules documentation to see if it is necessary to call them explicit on a regular base.

## Frontend (web page) start
The runtime uses the index.html and the framework scripts "_runtime.js" which loads all frontend pages from "_pages.html" into the "available pages container". 

- The module id is used to address the page and is in format "`$(moduleID)`Page".
- The menu structure of the frontend will be created and the page(s) can be selected.
- "id" attributes will be moved to "data-id" attributes, so they do not conflict.

## Frontend (web page) select
When the page is selected a PageHandler instance
will load the page into the main view of the frontend by:
- copying "data-id" attributes to "id"
- generating elements from templates
- translating the page into the current language
- inserting the module configuration values
- enabling / disabling parts depending of authentication state
- enabling / disabling parts depending of the module configuration

The PageHandler is an instance of CPageHandler (default) or a derived Handler if defined by the module.

When the user changes the page, the current view page will be "destroyed" and removed.

