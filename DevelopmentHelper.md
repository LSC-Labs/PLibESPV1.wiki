# Development Helper
The development helper offers you a bunch of macros and functions to support you.

## Debugging Helper
> To ease the debugging, you can insert information into your code that are written to the serial port on runtime, when you compile
> your code with debugging enabled.
To enable the Debug mode (and to tell the macros they should become active) you have to define the constant DEBUG_INFOS in your config file - in this case the platformio.ini

### define DEBUG_INFOS
When defining DEBUG_INFOS the following macros are available, otherwise the macros will expanded to the NULL_FUNCTION => `{}`

#### Macros writing to the serial port
|Macro|Parms|Function
|--   |-- |--
|DEBUG_TODO(str) | str (psz) |Writes "`TODO in file %s (%d): (%str)`".<br/>Reminder to implement the requested info.
|DEBUG_FUNC_TODO(str)| str (psz) | Writes a "`TODO in file %s (line %d) -> %s()`": (%str)".</br>Reminder to implement the requested info.
|DEBUG_FUNC_START()||Writes "`[D] Function start %s`", where %s is the current function name.
|DEBUG_FUNC_START_PARMS(str,...)|str (psz)<br/>... args|Same as DEBUG_FUNC_START but also with args in printf syntax that will be shown.
|DEBUG_FUNC_END()||Writes "`[D] Function -end-: %s`". In combination with DEBUG_FUNC_START you can see when the function was entered and exited.
|DEBUG_FUNC_END_PARMS(str,...)|str (psz)<br/>... args|Same as DEBUG_FUNC_END but also with args in printf syntax that will be shown.
|DEBUG_INFO(str)|str (string)|Writes "`[D] %str`"
|DEBUG_INFOS(str,...)|str (psz)<br/>... args|Writes "`[D] %str`" to show the requested string with parms
|DEBUG_JSON_OBJ(oJsonObj)|oJsonObj (Json)|Serializes the json object with serializeJson() to the serial port.</br>Use to get info about the JSON object.

#### Additional macros
|Macro|Parms|Function
|--   |-- |--
|DEBUG_DELAY(ms)|ms (unsigned long)|insert a delay(%ms) into the code.<br/>Be aware, this could cause side effects if called only in debug mode.
|NULL_POINTER_STRING(str)|str (psz)|if the pointer is a nullptr, the result will be "`-nullptr-`" otherwise the string itself.
|NULL_FUNCTION||A void block with no content "`{}`", used to remove functions i.E. in release mode

