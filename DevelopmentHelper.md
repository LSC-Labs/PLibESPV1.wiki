# Development Helper

The development helper (`DevelopmentHelper.h`) offers macros to support you while developing.

## Debugging helper

> To ease the debugging, you can insert information into your code that is written to the serial port at runtime,
> when you compile with debugging enabled. In a release build the macros are removed completely.

To enable the debug mode, define `DEBUGINFOS` in your build flags (`platformio.ini`):

```ini
build_flags = -D DEBUGINFOS
```

Without `DEBUGINFOS` the macros expand to `NULL_FUNCTION` => `{}`.

Most modules undefine `DEBUGINFOS` unless their own debug flag is set, so you can debug a single module:

`DEBUG_LSC_AESCRYPT`, `DEBUG_LSC_APPL`, `DEBUG_LSC_BUTTON`, `DEBUG_LSC_CONFIGHANDLER`, `DEBUG_LSC_FILESYSTEM`,
`DEBUG_LSC_INPUTPINCONTROLLER`, `DEBUG_LSC_JSON`, `DEBUG_LSC_LIGHTSWITCH`, `DEBUG_LSC_LOGGING`, `DEBUG_LSC_MDNS`,
`DEBUG_LSC_MQTT`, `DEBUG_LSC_NTPHANDLER`, `DEBUG_LSC_OUTPUTPINCONTROLLER`, `DEBUG_LSC_RGBLED`, `DEBUG_LSC_SECURITY`,
`DEBUG_LSC_STATUSHANDLER`, `DEBUG_LSC_STATUSLED`, `DEBUG_LSC_UTILS`, `DEBUG_LSC_VARS`, `DEBUG_LSC_WEBSERVER`,
`DEBUG_LSC_WEBSOCKET`, `DEBUG_LSC_WIFI`, `DEBUG_LSC_WEBROUTES`

```ini
build_flags = -D DEBUGINFOS -D DEBUG_LSC_MQTT
```

### Macros writing to the serial port

| Macro | Parameters | Output |
| --- | --- | --- |
| `DEBUG_INFO(str)` | str (literal) | `[D] (<file> #<line>): <str>` |
| `DEBUG_INFOS(str, ...)` | str (literal), args | Same with arguments in printf syntax |
| `DEBUG_FUNC_INFO(str)` | str (literal) | `[D] (<file> #<line> <function>()): <str>` |
| `DEBUG_FUNC_INFOS(str, ...)` | str (literal), args | Same with arguments |
| `DEBUG_FUNC_START()` | | `[D] Function start >>>: <function>` |
| `DEBUG_FUNC_START_PARMS(str, ...)` | str (literal), args | Same with arguments - i.e. the parameters of the function |
| `DEBUG_FUNC_END()` | | `[D] Function end <<<<<: <function>` - shows with `DEBUG_FUNC_START` when the function was entered and left |
| `DEBUG_FUNC_END_PARMS(str, ...)` | str (literal), args | Same with arguments - i.e. the result |
| `DEBUG_JSON_OBJ(oJsonNode)` | JsonNode | Prints the [JsonNode](JsonNode) pretty formatted |
| `DEBUG_TODO(str)` | str | `TODO - (<file> - #<line>): <str>` - reminder |
| `DEBUG_TODO_INFUNC(str)` | str | `TODO - (<file> - #<line> <function>()): <str>` |

> `str` is a string literal - it is concatenated with the format at compile time.

With `DEBUG_SHORT_INFOS` the file name and line number are omitted in `DEBUG_INFO` / `DEBUG_INFOS`.

### Additional macros

| Macro | Parameters | Function |
| --- | --- | --- |
| `DEBUG_DELAY(ms)` | ms (unsigned long) | Inserts a `delay(ms)`. Be aware - this can cause side effects (also in async callbacks), and only exists in debug mode. |
| `NULL_POINTER_STRING(str)` | str (`const char *`) | `"-nullptr-"` if the pointer is `nullptr`, otherwise the string itself. Always available. |
| `NULL_FUNCTION` | | An empty block `{}` - used to remove functions, i.e. in release mode. |

## Other build flags

| Definition | Description |
| --- | --- |
| `NO_LOGGING` | Removes all `ApplLog...` macros - see [Logging](Logging) |
| `TRACE` | Enables the `ApplLogTrace...` macros |
| `PIO_FRAMEWORK_ARDUINO_ENABLE_EXCEPTIONS` | Enables exception handling (`LSC_ENABLE_EXCEPTIONS`) - exceptions in message receivers are caught |
| `NATIVE_RUNTIME` | Compiles parts of the runtime on the host (native tests) - `String` is mapped to `std::string` |

## Tests

The project contains test scripts:

| Script | Description |
| --- | --- |
| `runNativeTests` | Native tests on the host (googletest) - JsonNode, message bus, containers, ... |
| `runModuleTests` | Tests on the device |
| `runSecurityTests` | Tests of the security functions |
| `runJavaScriptTests` | Tests of the web frontend (`npm run test-web`) |
