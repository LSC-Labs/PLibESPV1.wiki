# Logging

The logging is based on the [message bus](MessageBus). A log entry is sent as event (`MSG_LOG_ENTRY` /
`MSG_LOG_ENTRY_JSON`) and every registered **log writer** decides if and where it writes the entry.
So you can add your own log destinations (file, MQTT, WebSocket, ...) without changing the code that logs.

```cpp
#include <Appl.h>
```

## Logging in your code

Use the macros - they can be removed all at once with the build flag `NO_LOGGING`.

| Macro | Type | Description |
| --- | --- | --- |
| `ApplLogInfo(msg)` | `I` | Information |
| `ApplLogVerbose(msg)` | `V` | Verbose information |
| `ApplLogWarn(msg)` | `W` | Warning |
| `ApplLogError(msg)` | `E` | Error |
| `ApplLogTrace(msg)` | `T` | Trace - only active with build flag `TRACE` |
| `ApplLogInfoWithParms(fmt, ...)` | `I` | With parameters in printf syntax |
| `ApplLogVerboseWithParms(fmt, ...)` | `V` | |
| `ApplLogWarnWithParms(fmt, ...)` | `W` | |
| `ApplLogErrorWithParms(fmt, ...)` | `E` | |
| `ApplLogTraceWithParms(fmt, ...)` | `T` | Only with `TRACE` |

```cpp
ApplLogInfo(F("Device started"));
ApplLogWarnWithParms(F("Sensor %d not responding (%s)"), nSensor, pszReason);
```

> Flash strings (`F("...")`) are supported and save RAM.

The macros call `Appl.Log`, an instance of `CEventLogger`:

| Member | Description |
| --- | --- |
| `void log(const char *pszType, const char *pszMessage, ...)` | Format and publish a log entry. |
| `void log(const char *pszType, const __FlashStringHelper *pszMessage, ...)` | Same with a flash string. |
| `void log(const char *pszType, JsonNode *pDoc)` | Publish a JSON document as log entry. |
| `logInfo()`, `logVerbose()`, `logWarning()`, `logError()`, `logTrace()`, `logException()`, `logDebug()` | Short forms, i.e. `Appl.Log.logInfo("text %d", n)`. |

A formatted entry is limited to `LOG_ENTRY_BUFFER_SIZE` (512) characters.

> Log calls from other contexts (async web server, WebSocket, MQTT callbacks) are queued on the message bus and
> written in the loop - the log writers do not need to be thread safe.

## Log types

| Char | Name | Level index | Written |
| --- | --- | --- | --- |
| `I` | Info | 1 | if level >= 1 |
| `V` | Verbose | 2 | if level >= 2 |
| `T` | Trace | 5 | if level >= 5 |
| `W` | Warning | 6 | always |
| `E` | Error | 7 | always |
| `D` | Debug | 8 | if level >= 8 |
| `X` | Exception | 9 | always |

The default level of a log writer is 3 (info and verbose). Warnings, errors and exceptions are always written.

## Log writers

`CLogWriter` is the base class - it is an `IMsgEventReceiver` and filters the entries by the log level.

| Member | Description |
| --- | --- |
| `int setLogLevel(int nLogLevel)` | Set the maximum level index to write. Returns the previous level. |
| `int getLogLevel()` | Current level. |
| `virtual void writeLogEntry(const char *pszType, const char *pszMessage)` | Override to write a text entry. |
| `virtual void writeLogEntry(const char *pszType, JsonNode *pDoc)` | Override to write a JSON entry. |

Available writers:

| Class | Description |
| --- | --- |
| `CStreamLogWriter(Stream *pStream)` | Writes `[<type>] <message>` to an Arduino stream. |
| `CSerialLogWriter` | Stream writer for `Serial`. Created automatically by `Appl.init()` if the config value `logToSerial` is `true` (default). |

### Own log writer

```cpp
class CMqttLogWriter : public CLogWriter {
public:
    void writeLogEntry(const char *pszType, const char *pszMessage) override {
        // i.e. publish errors via MQTT
        if(*pszType == 'E') oMQTT.publishDeviceTopic("log", pszMessage);
    }
};

CMqttLogWriter oLogWriter;
// in setup():
oLogWriter.setLogLevel(7);
Appl.MsgBus.registerEventReceiver(&oLogWriter, "MqttLog");
```

## See also

- [Development Helper](DevelopmentHelper) - debug macros that are removed in release builds
