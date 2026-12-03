# Web Frontend

The web frontend is a single page application (`index.html` + `_runtime.js`). The pages of the modules are joined into
`_pages.html` at build time, compressed and embedded into the firmware (see [Web Server](WebServer#setup)).
The frontend talks to the device with the [WebSocket](WebSocket).

## Pages of the library

Located in `src/web/pages`:

| Page | Menu | Description |
| --- | --- | --- |
| `_Defaults` | | Common elements and translations |
| `Status` | | Status of the device (start page) |
| `WiFi` | Settings / WiFi | [WiFi](WiFiController) configuration incl. scan |
| `MQTT` | Settings / MQTT | [MQTT](MQTTController) configuration |
| `Device` | Settings / Device | Device name, password, ... |
| `Backup` | Maintenance / Backup | Backup and restore of the configuration (authenticated) |
| `Firmware` | Maintenance / Firmware | Firmware update (OTA) |
| `System` | Maintenance / System | System status, restart, factory reset (authenticated) |
| `ChartJSLoader` | | Loader for Chart.js (script only) |
| `Test` | | Test page |

## Structure of a page

A module offers a "page" in its own folder:

| Part | Description |
| --- | --- |
| `page.html` | The HTML code of the page |
| `page.js` | Optional - the code supporting the page (i.e. an own page handler) |
| `page.css` | Optional - stylesheets used by the page |
| `i18n/xx.json` | Language files (`en.json`, `de.json`, ...) |

```html
<div id="MQTTPage" data-menu='{"name":"Settings|MQTT","title":"MQTT","icon":"MQTT"}'>
    <legend data-i18n="MQTT.title"></legend>
    <div data-viewon="enabled=1" data-auth="RO">
        <input type="text" data-cfg="host">
    </div>
</div>
```

### Declarations

| Attribute | Description |
| --- | --- |
| `id="<moduleID>Page"` | Root element of the page. The id is moved to `data-id` until the page is shown. |
| `data-menu='{...}'` | Menu entry: `name` (`"Group\|Entry"`), `title`, `icon` and optional `attr` (i.e. `{"data-auth":"1"}` to show the entry only when signed in). |
| `data-cfg="<key>"` | Binds the element to a configuration value of the module section. |
| `data-i18n="<key>"` | Translated text. `@title:<key>` translates the title attribute. |
| `data-viewon="<key>=<value>"` | Shows the element only if the configuration value matches. |
| `data-auth="1"` / `data-auth="RO"` | Element needs authentication / is read only without authentication. |
| `data-icon="<name>"` | Reusable SVG icon. |
| `$(name)` | Template placeholder, replaced at build time (i.e. `$(col-label-class)`). |

## Build (pages.json)

The scripts in `scripts/` build the frontend. They are configured with a `pages.json` in the root of your project.

```json
{
    "usePages": [
        "lib/PLibESPV1/src/web/pages/Status",
        "lib/PLibESPV1/src/web/pages/WiFi",
        "src/web/pages/MyModule"
    ],
    "locations": {
        "webSource": "src/web",
        "webDist"  : "dist/web",
        "webPacked": "dist/tmp",
        "includes" : "include/web"
    },
    "sync": {
        "files": [ "lib/PLibESPV1/src/web/js/_runtime.js > src/web/js/_runtime.js" ]
    }
}
```

| Section | Property | Type | Description |
| --- | --- | --- | --- |
| usePages | | Array[string] | The pages that should be available in your frontend. |
| sync | | object | Elements to be synced |
| | files | Array[string] | Sync commands like `"source > dest"` - see below |
| locations | | object | Locations of the elements |
| | webSource | string | Base directory of the web sources |
| | webDist | string | Web server area. Generated files are stored here, so they can be distributed to a web server. |
| | webPacked | string | The generated web files in compressed form (gzip) |
| | includes | string | C++ include directory for the compiled files (`web/*.gz.h`) |

Build steps:

1. `_buildPages.js` joins the HTML, scripts, stylesheets and language files of all pages into `_pages.html`,
   `_pages.js`, `_pages.css` and the language files.
2. `_compilePages.js` inlines the stylesheets and scripts into `index.html`, compresses the files and creates the
   C++ headers (`index.html.gz.h`, `_pages.html.gz.h`, `en.json.gz.h`, ...).
3. `WebRoutes.cpp` includes the headers and registers the routes.

The CSS is compiled from `scss/` with `npm run css-compile` (a subset of Bootstrap 5).

## Sync files (`npm run sync-RuntimeFiles`)

`scripts/syncFiles.js` processes the instructions in `sync.files` of pages.json: `"<source> <cmd> <target>"`.
The source is searched in the project first, then in `sync.locations` (default `.` and `lib/PLibESPV1`).

| cmd | Description |
| --- | --- |
| `=` | Copy only, if the target does not exist (initial copy, i.e. templates) |
| `>` | Copy source to target, if the source is newer |
| `<` | Copy the target back to the source, if the target is newer |
| `<>` | Copy in the direction of the newer file |

If the source is a **folder**, all files of the folder (including sub folders) are synced into the target folder with
the same command, i.e. to take over a page of the library into the project:

```text
"lib/PLibESPV1/src/web/pages/Status  =  src/web/pages/Status"
```

Each file is reported with its result:
🆕 new (copied) · 🔄 updated (overwritten) · ⬅️ copied back · ✅ up to date · ⏭️ kept (`=`, target exists) ·
⚠️ source missing · ❌ error.
A summary is printed at the end, the exit code is 1 if an error occurred.

> The `sync-RuntimeFiles` npm script is defined in the project (i.e. the
> [ESP-ProjectTemplate](https://github.com/LSC-Labs/ESP-ProjectTemplate)).
