# :gear: CMQTTController

> An MQTT client (based on AsyncMqttClient) to send and receive messages from an MQTT broker like Mosquitto.

- Device state, availability (last will) and heartbeat with the application status
- Command topics - received messages are sent on the message bus
- Home Assistant MQTT auto discovery
- Automatic reconnect when WiFi is available
- Thread safe: the async callbacks only store data, events and publishing are done in the loop

```cpp
#include <MQTTController.h>
```

## Setup

```cpp
CMQTTController oMQTT;

void setup() {
    Appl.registerModule("mqtt", &oMQTT);
    ...
    Appl.readConfigFrom(JSON_APPL_CONFIG_FILE);
    oMQTT.setup();                     // uses the configuration - connects when WiFi is available
    Appl.start();                      // MSG_APPL_STARTED => Home Assistant discovery
}
```

`void setup(int nPublishInterval = -1)`
> Configures server, credentials, topics and last will and starts connecting.
> `nPublishInterval` overrides the heartbeat interval in seconds (`< 0` keeps the configured value).
> Call it again after the configuration was changed.

## Topics

All topics are below the topic prefix (config `topic`), i.e. `home/kitchen`.

| Topic | Direction | Retained | Description |
| --- | --- | --- | --- |
| `<topic>/status` | publish | yes | Availability: `online` after connect, `offline` as last will |
| `<topic>/state` | publish | optional | Device state - `publishDeviceState()` / `MSG_MQTT_SEND_JSONSTATE` |
| `<topic>/info` | publish | no | Heartbeat: the application status (JSON), every `syncrate` seconds and directly after connect |
| `<topic>/msg` | publish | no | Default topic of `MSG_MQTT_SEND_JSONNODE` |
| `<topic>/cmd/#` | subscribe | | Commands for the device - sent on the bus as `MSG_MQTT_MSG_RECEIVED` |
| `<hatopics>/status` | subscribe | | Home Assistant status - the discovery is published again when HA comes online |
| `<hatopics>/device/<hostname>/config` | publish | no | Home Assistant device discovery |

## Messages

### Sent on the message bus

| Message | pMessage | nMsgInfo | Description |
| --- | --- | --- | --- |
| `MSG_MQTT_STARTING` | `CMQTTController *` | 0 | Connecting to the broker |
| `MSG_MQTT_CONNECTED` | `CMQTTController *` | 0 | Connection established |
| `MSG_MQTT_DISCONNECTED` | `CMQTTController *` | disconnect reason | Connection lost |
| `MSG_MQTT_MSG_RECEIVED` | `MQTTMessage *` | 0 | A message was received (in the loop). The message is deleted after the call - copy the data you need. |
| `MSG_HA_FILL_DISCOVERY` | `JsonNode *` | 0 | Discovery document - add or correct data |
| `MSG_HA_FILL_DISCOVERY_CMPS` | `JsonNode *` | 0 | Component area (`cmps`) of the discovery - insert your components |

`MQTTMessage` contains `Topic`, `Message` (payload, zero terminated) and `DeviceCmdTopic` (the part behind
`<topic>/cmd/`, or `nullptr` if it is no command topic). `isDeviceTopic()` / `isDeviceCommandTopic()` check the topic.

```cpp
int receiveEvent(const void *pSender, int nMsg, const void *pMessage, int nInfo) override {
    if(nMsg == MSG_MQTT_MSG_RECEIVED && pMessage) {
        MQTTMessage *pMsg = (MQTTMessage *) pMessage;
        if(pMsg->DeviceCmdTopic && strcmp(pMsg->DeviceCmdTopic, "light") == 0) {
            bool bOn = strcmp(pMsg->Message, "ON") == 0;     // <topic>/cmd/light  ON|OFF
            ...
        }
    }
    return EVENT_MSG_RESULT_OK;
}
```

### Received from the message bus

| Message | pMessage | nMsgInfo | Description |
| --- | --- | --- | --- |
| `MSG_MQTT_SEND_JSONSTATE` | `JsonNode *` | `MQTT_SEND_RETAINED` (optional) | Publish the node as device state (`<topic>/state`) |
| `MSG_MQTT_SEND_TEXTSTATE` | `const char *` | `MQTT_SEND_RETAINED` (optional) | Publish the text as device state |
| `MSG_MQTT_SEND_JSONNODE` | `JsonNode *` | `MSG_JSON_OBJECT` / `MSG_JSON_PAYLOAD` | Publish the node on `<topic>/msg` (QoS 2). With `MSG_JSON_PAYLOAD` only the element `payload` is sent; the optional elements `topic`, `qos` and `retain` of the node are used. |
| `MSG_APPL_STARTED` | | | Publishes the Home Assistant discovery |
| `MSG_APPL_LOOP` | | | Connect, heartbeat, received messages (`dispatch()`) |

```cpp
JsonNode oMsg;
oMsg["topic"]  = "sensor/temp";
oMsg["retain"] = true;
(*oMsg.getObject("payload", true))["value"] = 21.5f;
Appl.MsgBus.sendEvent(this, MSG_MQTT_SEND_JSONNODE, &oMsg, MSG_JSON_PAYLOAD);   // => <topic>/sensor/temp
```

## Members

| Member | Description |
| --- | --- |
| `void setup(int nPublishInterval = -1)` | Configure and start connecting (see above). |
| `bool enableConnection()` | Connects if enabled, WiFi is available and the retry delay (5 s) is over. Called in `dispatch()`. Returns `true` if connected. |
| `void publishDeviceState(JsonNode &oState, bool bRetain = false)` | Publish on `<topic>/state`. |
| `void publishDeviceState(const char *pszState, bool bRetain = false)` | Publish text on `<topic>/state`. |
| `void publishDeviceTopic(const char *pszTopic, JsonNode &oData, int nQOS = 0, bool bRetain = false)` | Publish a node on `<topic>/<pszTopic>`. |
| `void publishDeviceTopic(const char *pszTopic, const char *pszData, int nQOS = 0, bool bRetain = false)` | Publish text on `<topic>/<pszTopic>`. |
| `virtual void publishHeartBeat(bool bForceSend = false)` | Publish the application status on `<topic>/info`, if due or forced. |
| `const char * getDeviceCommandBaseTopicPath()` | `<topic>/cmd` |
| `bool isDeviceTopic(const char *pszTopic)` / `bool isDeviceCommandTopic(const char *pszTopic)` | Topic checks. |
| `void registerHomeAssistantComponent(const char *pszName, IHomeAssistantComponent *pHandler)` | See below. |
| `void unregisterHomeAssistantComponent(IHomeAssistantComponent *pHandler)` | Remove a component. |
| `MQTTConfig Config` / `MQTTStatus Status` | Public configuration and status. |

The controller is derived from `AsyncMqttClient` - all functions of the client (`publish()`, `subscribe()`, ...)
are available.

## Home Assistant

If `useha` is set, the controller publishes a **device discovery** on `<hatopics>/device/<hostname>/config`:
after `MSG_APPL_STARTED`, after each (re)connect of the device and when Home Assistant sends its birth message
(`online` on `<hatopics>/status`). If the message can not be sent (low memory), it is retried every 5 seconds.

The discovery contains the device (`dev`: name, model = `AppName`, version = `AppVersion`, configuration URL),
the origin (`o`), `state_topic`, `availability_topic` and the components (`cmps`).

Components are inserted by

- modules implementing `IHomeAssistantComponent`, registered with `registerHomeAssistantComponent()`, or
- receivers of `MSG_HA_FILL_DISCOVERY_CMPS` on the message bus.

Available components: [CWiFiController](WiFiController) (RSSI sensor), [CBatteryMeasure](BatteryMeasure) (voltage sensor).

### IHomeAssistantComponent

`void insertComponentDiscovery(const char *pszComponentName, JsonNode &oComponentArea, CMQTTController *pController)`
> Insert your component(s) into the component area `cmps`.
> `pszComponentName` is the name used at registration - use it for the value template, as the status of the module
> is in the section with this name. Use `pController` to get topics.

```cpp
class CMySensor : public ApplModule, public IHomeAssistantComponent {
public:
    void insertComponentDiscovery(const char *pszName, JsonNode &oCmps, CMQTTController *pController) override {
        JsonNode *pSensor = oCmps.createObject("my-temp");
        pSensor->setValue("p", "sensor");
        pSensor->setValue("device_class", "temperature");
        pSensor->setValue("unit_of_measurement", "°C");
        String strTemplate = String("{{ value_json.") + pszName + ".temp }}";
        pSensor->setValue("value_template", strTemplate);
        String strId = String(Appl.getDeviceID()) + "-my-temp";
        pSensor->setValue("unique_id", strId);
        // value from the heartbeat (application status) instead of the state topic
        String strTopic = pController->Config.PublishTopicPrefix + "/info";
        pSensor->setValue("state_topic", strTopic);
    }
    ...
};

// setup():
Appl.registerModule("my", &oMySensor);
oMQTT.registerHomeAssistantComponent("my", &oMySensor);
```

See [MQTT discovery](https://www.home-assistant.io/integrations/mqtt/#mqtt-discovery) of Home Assistant.

## Configuration fields

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | bool | `false` | MQTT client is enabled |
| `host` | string | | Hostname or IP address of the broker |
| `port` | int | `1883` | Port of the broker (1 - 65535) |
| `user` | string | | User to connect to the broker |
| `passwd` | string | | Password of the user (hidden as `******`) |
| `topic` | string | | Topic prefix of the device |
| `autotopic` | bool | `false` | Add a unique id to the topic prefix (frontend option - currently stored, but not evaluated by the runtime) |
| `syncrate` | int | `60` | Heartbeat interval in seconds, `0` = no periodic heartbeat |
| `useha` | bool | `false` | Publish Home Assistant discovery |
| `hatopics` | string | `"homeassistant"` | Home Assistant discovery prefix |

## Status information

| Key | Type | Description |
| --- | --- | --- |
| `isEnabled` | bool | MQTT is enabled |
| `isConnected` | bool | Connected to the broker |
| `started` | unsigned long | Connection start (millis) |
| `disconTS` | unsigned long | Last disconnect (millis) |
| `disconReasonRC` | int | Last disconnect reason (code) |
| `disconReason` | string | Last disconnect reason (text) |

## Preprocessor definitions

| Definition | Default | Description |
| --- | --- | --- |
| `MQTT_MAX_RECV_MESSAGE_SIZE` | `2048` | Larger inbound messages are dropped |
| `MQTT_MAX_QUEUED_MESSAGES` | `10` | Inbound messages waiting for the dispatch |
