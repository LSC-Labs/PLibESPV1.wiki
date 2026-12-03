# :gear: CWebServer

> An asynchronous web server (based on ESPAsyncWebServer) as module. It delivers the web frontend, offers a REST API,
> file access and the firmware update (OTA).

- Default routes: login, status, firmware update
- File management (list, upload, download) with authentication
- Basic authentication or access token (from `/login`)
- Captive portal support (redirect of unknown pages)
- Memory guard: new connections are rejected when the heap is low - protects the WiFi stack
- Starts automatically when WiFi is connected

```cpp
#include <WebServer.h>
#include <WebRoutes.h>
```

## Setup

```cpp
CWebServer oWebServer(80);
CWebSocket oWebSocket("/ws");

void setup() {
    Appl.registerModule("web", &oWebServer);     // needed for MSG_APPL_LOOP, WiFi and captive portal events
    ...
    oWebServer.addHandler(&oWebSocket);
    registerWebRoutes(oWebServer);              // default, file and application routes
}
```

`registerWebRoutes()` is defined in `WebRoutes.cpp` of your project. Copy the templates
`src/WebRoutes.cpp.template` and `include/WebRoutes.h.template` into your project and add your own routes there.
The template registers:

- `registerDefaults()` and `registerFileAccess()`
- the embedded (gzipped) frontend: `/index.html`, `/_pages.html`, `/i18n/de.json`, `/i18n/en.json` -
  delivered with an ETag, the browser gets `304 Not Modified` until a new firmware is installed
- the API routes `/apiV1/status` and `/apiV1/sysstatus`

> All route handlers run in the async context (ESP32: AsyncTCP task, ESP8266: SYS context).
> Never build status or config data there - use the snapshots `Appl.getStatusSnapshot()` and
> `Appl.getSystemStatusSnapshot()`. Send events with `postEvent...()` - see [MessageBus](MessageBus#events-from-other-contexts).

## Routes

| Route | Method | Auth | Description |
| --- | --- | --- | --- |
| `/` | GET | - | Rewritten to `/index.html` |
| `/login` | GET | yes | Checks the credentials and returns an access token in the response header `AUTHTOKEN` |
| `/status` | GET | - | Status of the device (JSON snapshot) |
| `/update` | POST | yes | Firmware update (multipart upload). The device reboots after a successful update. |
| `/files/list` | GET | yes | List of the files (JSON - see [FileSystem](FileSystem#getfilelist)) |
| `/files/upload` | GET | yes | Simple upload form |
| `/files/upload` | POST | yes | Upload a file into the root of the file system |
| `/files/get/<name>` | GET | yes | Download a file |
| `/apiV1/status` | GET | - | Status (template route) |
| `/apiV1/sysstatus` | GET | - | System status (template route) |
| unknown | any | - | `404` - or a redirect to the captive start page, if the captive portal is active |

### Authentication

A request is authenticated, if

- the basic auth credentials are valid: user `admin` (`Config.UserName`) and the device password
  (`Appl.getDevicePwd()`), or
- the header `AUTHTOKEN` contains a valid access token from `/login`. The token is bound to the client IP address
  and valid for 30 minutes - see [Security](Security#caccesstoken).

Failed attempts are written to the log.

File names for upload and download must be plain names (no path, no `..`, max. 31 characters).

### Firmware update (OTA)

The update is sent as multipart POST to `/update`. Only one update can run at a time.
The progress is published on the message bus, i.e. for the [status LED](RGBLed#csysstatusled):

| Message | pMessage | nMsgInfo | Description |
| --- | --- | --- | --- |
| `MSG_OTA_START` | `const char *` file name | - | Update started |
| `MSG_OTA_PROGRESS` | - | bytes written | Sent every 32 KB |
| `MSG_OTA_END` | - | bytes written | Update finished successfully - reboot follows |
| `MSG_OTA_ERROR` | `const char *` error text | - | Update failed |

## Members

| Member | Description |
| --- | --- |
| `CWebServer(int nPortNumber = 80)` | Create the server. |
| `void begin()` | Start the server. Called automatically on `MSG_WIFI_CONNECTED`. Multiple calls are ignored. |
| `void end()` | Stop the server. |
| `void registerDefaults()` | Register `/`, `/login`, `/status`, `/update` and the not-found handler. |
| `void registerFileAccess()` | Register the `/files/...` routes. |
| `void deliverFile(AsyncWebServerRequest *pRequest)` | Deliver a file of the file system (authenticated). |
| `virtual void setNewAuthHeader(AsyncWebServerRequest *, AsyncWebServerResponse *)` | Add a new access token to the response. |
| `static bool isValidFileName(const String &strName)` | `true` for a plain file name. |
| `WebServerConfig Config` | Configuration (`AutoRedirectMode`, `UserName`, `authenticate()`). |
| `WebServerStatus Status` | Status (`Started`, `CaptivePortalActive`, `AutoRedirectMode`, `RejectedConnections`). |

Add your own routes with the functions of ESPAsyncWebServer (`on()`, `addHandler()`, ...).
Use `oWebServer.Config.authenticate(pRequest, "reason", true)` to protect them.

## Messages

| Message | Direction | Description |
| --- | --- | --- |
| `MSG_WIFI_CONNECTED` | receive | Starts the server (if not started yet) |
| `MSG_CAPTIVE_PORTAL_STARTED` / `MSG_CAPTIVE_PORTAL_STOPPED` | receive | Switches the redirect of unknown pages - send them from your captive portal (DNS server) |
| `MSG_APPL_LOOP` | receive | Executes the reboot after a successful firmware update |
| `MSG_REBOOT_REQUEST` | send | After a firmware update (`"Firmware update"`) |
| `MSG_OTA_*` | send | Firmware update progress (see above) |

## Configuration fields

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `autoRedirectMode` | bool | `true` | While the captive portal is active, unknown pages are redirected to the start page |

> The web password is the device password (`devicepwd`) of the [application](Application#application-settings-root-of-the-configuration).
> An old `web/httpPasswd` is migrated automatically.

## Status information

| Key | Type | Description |
| --- | --- | --- |
| `started` | bool | Server is started |
| `captivePortal` | bool | Captive portal is active |
| `autoRedirectMode` | bool | Unknown pages are currently redirected |
| `rejected` | unsigned long | Connections rejected because of low memory |

## Preprocessor definitions

| Definition | Default | Description |
| --- | --- | --- |
| `WEBSERVER_CAPTIVE_START_PAGE` | `"/"` | Page the captive portal redirects to |
| `WEBSERVER_MIN_FREE_HEAP` | `8192` | New connections are rejected below this free heap (bytes) |
| `WEBSERVER_MIN_FREE_BLOCK` | `4096` | New connections are rejected if the largest free block is smaller (bytes) |
| `WEBROUTES_ETAG` | build date/time | ETag of the embedded pages (WebRoutes.cpp) |
| `DEBUG_LSC_WEBROUTES` | | Debug output of WebRoutes.cpp |
