# :gear: JsonNode (CJsonNode)

`JsonNode` is the lightweight JSON implementation of the library with a small footprint for ESP devices.
It is used by all [interfaces](Interfaces) (config, status) and the message bus. It replaces ArduinoJson in the
interfaces of the library.

```cpp
#include <JsonNode.h>    // JsonNode is a define for CJsonNode
```

A node is either an **object**, an **array** or a **value**. Objects and arrays own their child nodes.

> A node is not copyable (it owns its children) - always pass nodes by reference.

## Creating and writing

```cpp
JsonNode oDoc;                                   // empty object
oDoc["name"]  = "Kitchen";                       // string
oDoc["level"] = 80;                              // number
oDoc["on"]    = true;                            // bool
oDoc.setValue("temp", 21.5f);

JsonNode *pNet = oDoc.getObject("net", true);    // create sub object
(*pNet)["ip"] = "192.168.1.10";

oDoc.setValue("net.mask", "255.255.255.0");      // dotted path

JsonNode *pList = oDoc.createArray("values");
pList->createElement()->setValue(1);
pList->createElement()->setValue(2);

Serial.println(oDoc.getAsJsonText());
// {"name":"Kitchen","level":80,"on":true,"temp":21.500000,"net":{"ip":"192.168.1.10","mask":"255.255.255.0"},"values":[1,2]}
```

| Member | Description |
| --- | --- |
| `JsonNode & operator[](const char *pszName)` | Returns the value element, creates it if not existing. Assign a value with `=`. |
| `CJsonNode * setValue(...)` | Set the value of this node (`const char *`, `String &`, `bool`, `int`, `unsigned int`, `float`, `long`, `long long`, `unsigned long`). |
| `CJsonNode * setValue(const char *pszName, ...)` | Set or create a named value. |
| `CJsonNode * createElement(const char *pszName = nullptr)` | Create or replace a value node. |
| `CJsonNode * createObject(const char *pszName = nullptr)` | Create or replace an object node. |
| `CJsonNode * createArray(const char *pszName = nullptr)` | Create or replace an array node. |
| `CJsonNode * getObject(const char *pszName, bool bCreateIfNotExist = false)` | Get a sub object (optionally created). |
| `CJsonNode * getArray(const char *pszName, bool bCreateIfNotExist = false)` | Get a sub array (optionally created). |
| `CJsonNode * getElement(const char *pszName, bool bCreateIfNotExist = false)` | Get a value node (optionally created). |
| `CJsonNode * createJsonPathToElement(const char *pszElement)` | Create all objects of a dotted path. |
| `void remove(const char *pszName)` | Remove and delete a direct child. |
| `void clear()` | Delete all children. |

> Names can be dotted paths (`"net.ip"`) in most functions.

> **Strings:** assign `const char *` or `String &`. A temporary `String` must be converted:
> `oDoc["ip"] = WiFi.localIP().toString().c_str();`

## Reading values

| Member | Description |
| --- | --- |
| `bool exists(const char *pszName)` | `true`, if the child (or path) exists. |
| `CJsonNode * find(const char *pszName)` | Find a child by name or dotted path, `nullptr` if not found. |
| `const char * getValue(const char *pszName, const char *pszDefault = nullptr)` | Raw text value. |
| `int getValueAsInt(const char *pszName, int nDefault = -1)` | Value as int. |
| `unsigned int getValueAsUnsignedInt(const char *pszName, unsigned int nDefault = 0)` | |
| `long getValueAsLong(...)` / `unsigned long getValueAsUnsignedLong(...)` | |
| `float getValueAsFloat(const char *pszName, float fDefault = -999.0)` | |
| `bool getValueAsBool(const char *pszName, bool bDefault = false)` | |
| `const char * getValueAsCharPointer(const char *pszName, const char *pszDefault)` | |
| `String & getValueAsString(const char *pszName, String &strDefault)` | |

All getters exist without name as well, to read the value of the node itself.

### storeValueIf - the safe way for configurations

`storeValueIf()` only changes the target, if the key exists **and** the value has the correct type.
It returns `true`, if the value was stored. This is the recommended way in `readConfigFrom()`.

| Member | Description |
| --- | --- |
| `bool storeValueIf(const char *pszName, String &strTarget)` | Text value. |
| `bool storeValueIf(const char *pszName, int *pnTarget)` | Numeric value (also `unsigned int *`, `long *`, `float *`). |
| `bool storeValueIf(const char *pszName, bool *pbTarget)` | Boolean value. |
| `bool storeValueIfNot(const char *pszName, String &strTarget, const char *pszIfNot)` | Text value, but not if it is `pszIfNot` (i.e. the password mask). |

```cpp
void readConfigFrom(JsonNode &oCfg) override {
    oCfg.storeValueIf("name", m_strName);
    int nPort = m_nPort;
    if(oCfg.storeValueIf("port", &nPort) && nPort > 0 && nPort <= 65535) m_nPort = nPort;
    oCfg.storeValueIfNot("passwd", m_strPasswd, HIDDEN_PASSWORD_MASK);
}
```

### Type checks

`isJsonObject()`, `isJsonArray()`, `isJsonValue()`, `isNumberValue()`, `isBooleanValue()` - each with and
without name. `getType()` returns `OBJECT`, `ARRAY` or `VALUE`.

### Iterating

```cpp
for(JsonNode *pChild : oDoc.Elements) {
    Serial.printf("%s = %s\n", pChild->Name.c_str(), pChild->getValue());
}
```

`Name` is the key of the node, `Elements` the list of children, `getParentNode()` the parent.

## Parsing

`const char * parse(const char *pszJsonData, bool bLenient = false)`
> Parses a complete JSON document and replaces the content of the node.
> Returns `nullptr` on error - the node is unchanged then. `getLastParseErrorOffset()` returns the position of the error.

- Maximum nesting depth is 32.
- Duplicate keys and embedded `\u0000` are rejected.
- `bLenient = true` accepts files written by older versions: duplicate keys (last wins), empty values, trailing commas,
  unquoted keys/texts, raw control characters, Latin-1 bytes, unknown escapes, a UTF-8 BOM and content behind
  the document.

```cpp
JsonNode oDoc;
if(!oDoc.parse(pszText)) {
    ApplLogErrorWithParms("Invalid JSON at offset %u", (unsigned) JsonNode::getLastParseErrorOffset());
}
```

## Serializing

| Member | Description |
| --- | --- |
| `const char * getAsJsonText()` | Compact JSON (internal cache, valid until the next change). |
| `const char * getAsJsonTextPretty()` | Pretty printed JSON. |
| `void serializeTo(String &strTarget, bool bPretty = false)` | Serialize directly into a string - saves heap for large documents. |
| `void dump(const char *pszPrefix = "")` | Print the tree to Serial (diagnostics). |

## Message payload structure

The WebSocket and the message bus use a common structure:

```json
{ "command": "update", "data": "status", "payload": { ... } }
```

`JsonNode * createPayloadStructure(const char *pszCommand, const char *pszDataType, const char *pszPayload = nullptr)`
> Creates the structure in this node and returns the payload node. A valid JSON text in `pszPayload` is inserted as
> JSON, other text as string.

## Native tests

`JsonNode` only depends on `Runtime.h`. With `NATIVE_RUNTIME` it compiles on the host (`String` = `std::string`),
so it can be tested without a device (`runNativeTests`).
