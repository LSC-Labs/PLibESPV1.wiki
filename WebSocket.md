# :gear: CWebSocket

> The WebSocket is the realtime connection between the web frontend and the device. It is a handler of the
> [web server](WebServer) and processes JSON commands like `getstatus`, `getconfig` or `saveconfig`.

As the WebSocket runs asynchronously, an incoming message (also fragmented over several frames) is stored in the
message queue of the `CWebSocket` object and processed later in the loop (`MSG_APPL_LOOP`).
This avoids long running code in the async context.

```cpp
#include <WebSocket.h>
```

## Setup

```cpp
CWebServer oWebServer(80);
CWebSocket oWebSocket("/ws");       // the frontend connects to /ws by default

void setup() {
    Appl.MsgBus.registerEventReceiver(&oWebSocket, "ws");   // needed - the queue is processed on MSG_APPL_LOOP
    oWebServer.addHandler(&oWebSocket);
}
```

> The WebSocket does **not** register itself on the message bus (the parameter `bRegisterOnMsgBus` of the
> constructor is ignored) - register it in `setup()`.

## Message format

The expected message is a JSON message:

```json
{
    "command" : "<command>",
    "token"   : "<AccessToken>",
    "payload" : { }
}
```

The answer uses the payload structure of [JsonNode](JsonNode#message-payload-structure):

```json
{ "command": "update", "data": "status", "payload": { } }
```

The command is not case sensitive. If authentication is needed, the call needs a valid access token, which is
generated during the sign-in (`/login` of the [web server](WebServer#authentication)). A command without a valid
token is answered with an access denied message:

```json
{ "command": "error", "data": "401", "AccessToken": "notValid",
  "payload": { "msg": "access denied", "command": "<command>", "type": "<type>" } }
```

## Commands

| Command | Auth | Functionality | Answer (data / payload) |
| --- | --- | --- | --- |
| `getstatus` | no | The status of the device. All modules have their own section. | `status` - the status |
| `getsysstatus` | no | The system status (chip, heap, flash, file system) | `sysstatus` - see [Application](Application#system-status) |
| `getconfig` | no | The configuration, passwords are hidden (!) | `config` - the configuration |
| `getbackup` | yes | The configuration file with passwords in clear text (!). Keep this file at a safe place. | `backup` / `config` - the configuration |
| `saveconfig` | yes | Stores the known configuration values persistently and reboots. Passwords are only changed if they are not the hidden placeholder. | - |
| `restorebackup` | yes | The payload is the new configuration file. The device reboots after the file is written. | `error` / `restorebackup` on failure |
| `restart` | yes | Restarts the device | - |
| `factoryreset` | yes | Deletes the configuration file and restarts - an access point is opened as in the initial state | - |
| `scanwifi` | no | Sends `MSG_WIFI_SCAN` on the message bus. The result (`MSG_WIFI_SCAN_RESULT`) is sent to the clients. | the scan result |
| `scanrf433` | no | Sends `MSG_RF433_SCAN` on the message bus (for an RF433 module) | depends on the module |

## Access control

By default, there are 2 states: authenticated (administrator) or not.

The commands that need authentication can be set

- at compile time with `WS_NEEDS_AUTH` - a comma separated list (default:
  `"saveconfig,getbackup,restorebackup,restart,factoryreset"`)
- at runtime with `setNeedsAuth(strCommands)`.

`getNeedsAuth()` returns the current list, `needsAuth(strCommand)` checks a single command (complete entries,
not case sensitive).

## Own commands

Commands that are not known by `dispatchJsonMessage()` are sent on the message bus as
`MSG_WEBSOCKET_DATA_RECEIVED` with the `CWebSocketMessage *` as payload, so your module can handle them.
`nMsgInfo` is `1` for a JSON message with an unknown command and `0` for a message that is no valid JSON.

```cpp
int receiveEvent(const void *pSender, int nMsg, const void *pMessage, int nInfo) override {
    if(nMsg == MSG_WEBSOCKET_DATA_RECEIVED && pMessage) {
        CWebSocketMessage *pMsg = (CWebSocketMessage *) pMessage;
        JsonNode oRequest;
        if(oRequest.parse(pMsg->pSerializedMessage)) {
            String strCmd = oRequest.getValue("command", "");
            if(strCmd == "mycommand") {
                JsonNode *pPayload = oRequest.createPayloadStructure("update", "my");
                (*pPayload)["value"] = 42;
                oWebSocket.sendJsonDocMessage(oRequest, pMsg);   // reply to the sender
            }
        }
    }
    return EVENT_MSG_RESULT_OK;
}
```

Alternatively derive from `CWebSocket` and override `dispatchJsonMessage()` or `dispatchMessage()`.

`CWebSocketMessage` contains `pSerializedMessage` (zero terminated), `MessageSize`, `MessageType`
(`WS_TEXT` / `WS_BINARY`), `ClientId`, `RemoteIP` and `pClient` (only valid during the dispatch, may be `nullptr` if
the client disconnected).

## Sending to the frontend

- Send `MSG_WEBSOCKET_SEND_JSONNODE` with a `JsonNode *` on the message bus - the node is sent to all clients.
- Or call `sendJsonDocMessage(oDoc)` (all clients), `sendJsonDocMessage(oDoc, pSocket, pClient)` or
  `sendJsonDocMessage(oDoc, pMessage)` (reply to a received message - safe if the client is gone).

## Members

| Member | Description |
| --- | --- |
| `CWebSocket(const char *pszSocketName, bool bRegisterOnMsgBus = true)` | Create the socket for the URL `pszSocketName`. |
| `void dispatchMessageQueue()` | Process all queued messages (called on `MSG_APPL_LOOP`). |
| `virtual bool dispatchMessage(CWebSocketMessage *pMessage)` | Process one message. |
| `virtual bool dispatchJsonMessage(JsonNode &oRequest, CWebSocketMessage *pMessage)` | Process one JSON command. Returns `false` for unknown commands. |
| `virtual String setNeedsAuth(const String &strCommands)` | Set the commands that need authentication. |
| `virtual String getNeedsAuth()` | Get the commands that need authentication. |
| `virtual bool needsAuth(String &strCommand)` | `true`, if the command needs authentication. |
| `void sendJsonDocMessage(...)` | Send a JSON document (see above). |
| `void sendAccessDeniedMessage(JsonNode &oDoc, CWebSocketMessage *pMessage)` | Send an access denied answer. |

Clients are cleaned up every minute.

## Preprocessor definitions

| Definition | Default | Description |
| --- | --- | --- |
| `WS_NEEDS_AUTH` | `"saveconfig,getbackup,restorebackup,restart,factoryreset"` | Commands that need authentication |
| `WS_MAX_MESSAGE_SIZE` | ESP32: `32768`, ESP8266: `8192` | Max. size of an assembled message (bytes) - larger messages are dropped |
| `WS_MAX_QUEUED_MESSAGES` | `8` | Max. messages waiting for the dispatch |
