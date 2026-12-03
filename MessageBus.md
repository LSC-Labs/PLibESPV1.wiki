# The Message Bus

> The message bus (`CEventHandler`) is a central component. It coordinates the communication between modules based
> on event messages. You implement only one interface to receive event messages from all modules and components,
> without the need of implementing a lot of specialized interfaces.

The application message bus is `Appl.MsgBus`. You can create your own `CEventHandler` in parallel to isolate
your communication.

```cpp
#include <Appl.h>
#include <Msgs.h>
```

## Event (message structure)

An event message consists of

| Part | Type | Description |
| --- | --- | --- |
| pSender | `const void *` | The object sending the message, or `nullptr` (static function, or the sender wants to receive its own message). |
| nMsg | int | Unique message id - see [message ids](#message-ids). |
| pMessage | `const void *` | The message object (pointer) - depends on the message id. |
| nMsgInfo / nClass | int | Detail information - depends on the message id. |

## How messages are processed

- A receiver has to be registered on the bus, i.e. with `Appl.MsgBus.registerEventReceiver(this, "name")`
  or with `Appl.registerModule()`.
- When an event is sent, all registered receivers are asked to process the message - except the sender.
- The receivers are called in the sequence they were registered.
- **Receivers are always called in the loop context** - see [events from other contexts](#events-from-other-contexts).
- Each receiver returns a status code to inform the sender:

| Status code | Value | Meaning |
| --- | --- | --- |
| `EVENT_MSG_RESULT_OK` | 0 | The processing was ok, continue with the next receiver |
| `EVENT_MSG_RESULT_WARN` | 1 | The processing has raised warnings, continue with the next receiver |
| `EVENT_MSG_RESULT_ERROR` | 2 | The processing has raised errors, continue with the next receiver |
| `EVENT_MSG_RESULT_STOP_PROCESSING` | 99 | The processing would result in an inconsistent state - stop the processing |
| `EVENT_MSG_CALL_AGAIN_WHEN_ALL_OK` | -9 | Accepted but not processed. Inform all other receivers, and if all return `EVENT_MSG_RESULT_OK`, call this receiver again |

The result of `sendEvent()` is the highest result value of all receivers. `EVENT_MSG_RESULT_STOP_PROCESSING` stops the delivery immediately; receivers that asked to be called again are only called if all others returned `EVENT_MSG_RESULT_OK`.

## IMsgEventReceiver

> The interface you implement to receive messages from the message bus.

`int receiveEvent(const void *pSender, int nMsg, const void *pMessage, int nMsgInfo)`

| Parameter | Type | Details |
| --- | --- | --- |
| pSender | `const void *` | The object sending the message, or `nullptr`. |
| nMsg | int | The id of the message. Use `MSG_USER_BASE + xxx` to define own messages. |
| pMessage | `const void *` | Depending on the message id, there could be a message. See the module documentation. |
| nMsgInfo | int | Depending on the message id, there could be additional info. See the module documentation. |

Return the correct status code.

A receiver unregisters itself automatically from all buses when it is destroyed.

### React on an event message

- Check the message id and process it if it is in your scope, otherwise ignore it and return `EVENT_MSG_RESULT_OK`.
- `MSG_APPL_LOOP` is sent on every `Appl.dispatch()` - keep the processing short.
- Tell the bus if you are satisfied, want to stop the processing, or need a call back after the others.
- The payload (`pMessage`) is only valid during the call. Copy the data if you need it later.

## Sending event messages

| Function | Description |
| --- | --- |
| `int sendEvent(void *pSender, int nMsgID, const void *pMessage, int nMsgType)` | Sends the event to all receivers. In the loop context the receivers are called immediately. |
| `bool postEvent(void *pSender, int nMsgID, int nMsgType = 0)` | Queues an event without payload - delivered in the loop. `false`, if the queue is full. |
| `bool postEventText(void *pSender, int nMsgID, const char *pszText, int nMsgType = 0)` | Queues an event with a **copy** of the text. Receivers get a `const char *`. |
| `bool postEventJson(void *pSender, int nMsgID, CJsonNode &oNode, int nMsgType = 0)` | Queues an event with a **copy** of the JSON node. Receivers get a `JsonNode *`. |
| `void processDeferredEvents()` | Delivers the queued events (called by `Appl.dispatch()`). |
| `size_t getDeferredEventCount()` | Number of queued events. |
| `static bool isLoopContext()` | `true`, if the caller runs in the loop / setup context. |

```cpp
#include <Appl.h>
#include <Msgs.h>

#define MY_UPDATE_MESSAGE (MSG_USER_BASE + 100)

class CMyClass {
public:
    void update(JsonNode &oData) {
        Appl.MsgBus.sendEvent(this, MY_UPDATE_MESSAGE, &oData, 0);
    }
};
```

### Events from other contexts

The network callbacks (AsyncTCP task on ESP32, SYS context on ESP8266 - web server, WebSocket, MQTT) and your
own FreeRTOS tasks run outside of the loop. The modules on the bus are not thread safe, so:

- `sendEvent()` **without** payload (`pMessage == nullptr`) from another context is queued automatically.
- `postEventText()` / `postEventJson()` copy the payload and are always queued - **use them in async callbacks**.
- `sendEvent()` **with** payload from another context is delivered directly - the bus cannot copy unknown payloads.
- Queued events are delivered before the next event sent in the loop (keeps the order) and at the latest by
  `Appl.dispatch()`.

The queue size is `EVENT_DEFERRED_MAX_ENTRIES` (ESP8266: 16, ESP32: 32). Events are dropped if the queue is full.

## Other functions

| Function | Description |
| --- | --- |
| `void registerEventReceiver(IMsgEventReceiver *pReceiver, const char *pszName = nullptr)` | Register a receiver. |
| `void unregisterEventReceiver(IMsgEventReceiver *pReceiver)` | Remove a receiver - also safe while an event is dispatched. |
| `bool isRegistered(IMsgEventReceiver *pReceiver)` | `true`, if the receiver is registered. |
| `void dumpReceiver()` | Print the registered receivers to Serial. |

## Message ids

Defined in `Msgs.h`. Own messages should start at `MSG_USER_BASE` (10000).

| Message | Id | pMessage | nMsgInfo | Description |
| --- | --- | --- | --- | --- |
| `MSG_APPL_STARTING` | 100 | - | - | Application starts (`Appl.init()`) |
| `MSG_APPL_INITIALIZED` | 102 | - | - | Application is initialized (`Appl.init()`) |
| `MSG_APPL_STARTED` | 103 | optional | optional | Setup is finished (`Appl.start()`) |
| `MSG_APPL_STATUS_CHANGED` | 105 | | | Status has changed |
| `MSG_APPL_LOOP` | 110 | optional | optional | Loop message (`Appl.dispatch()`) |
| `MSG_REBOOT_REQUEST` / `MSG_RESTART_REQUEST` | 198 | `const char *` source | delay in ms | Request a reboot |
| `MSG_APPL_SHUTDOWN` | 199 | - | - | Application is going down - close connections |
| `MSG_LOG_ENTRY` | 201 | `const char *` text | type char (`'I'`, `'W'`, ...) | Log entry - see [Logging](Logging) |
| `MSG_LOG_ENTRY_JSON` | 202 | `JsonNode *` | type char | Log entry as JSON |
| `MSG_BUTTON_ON` / `MSG_BUTTON_OFF` | 1021 / 1022 | - | pin | [Button](Button) pressed / released |
| `MSG_RF433_SCAN` | 1080 | client | - | Scan for RF433 messages |
| `MSG_WIFI_STARTING` ... `MSG_WIFI_ERROR` | 5000 - 5009 | | | See [WiFi Controller](WiFiController#messages) |
| `MSG_CAPTIVE_PORTAL_STARTED` / `_STOPPED` | 5050 / 5051 | | | Captive portal state - see [Web Server](WebServer) |
| `MSG_OTA_START` / `_END` / `_PROGRESS` / `_ERROR` | 5090 - 5093 | | | Firmware update - see [Web Server](WebServer#firmware-update-ota) |
| `MSG_WEBSOCKET_SEND_JSONNODE` | 5100 | `JsonNode *` | - | Send JSON to all WebSocket clients |
| `MSG_WEBSOCKET_DATA_RECEIVED` | 5101 | `CWebSocketMessage *` | 0 = no JSON, 1 = unknown command | Unknown WebSocket message - see [WebSocket](WebSocket#own-commands) |
| `MSG_MQTT_*` | 5300 - 5322 | | | See [MQTT Controller](MQTTController#messages) |
| `MSG_HA_FILL_DISCOVERY` / `_CMPS` | 5400 / 5401 | `JsonNode *` | - | Home Assistant discovery - see [MQTT Controller](MQTTController#home-assistant) |
| `MSG_USER_BASE` | 10000 | | | Start of user defined messages |
