# Interfaces
A module has to implement the interface needed if it was to participate of the global functionalities.

- Status of an module. This can be shown on a web frontend or is sent to a message broker or status database
- Configuration of an module. This is used to store or read the current configuration like the used wlan ssid. 
- Messaging to receive messages from other modules.

## IConfigHandler
Has to be implemented when you want to participate from the global config load sequence at boot time, a user config restore, to persistant save the configuration of the module in the memory or for a user backup job.

To enable this interface, you have to implement 2 functions
### ✔ `void writeConfigTo(JsonObject &node, bool hideCritical)`
You have to write your configuration into the JSON object
#### JsonObject &node
 - A JsonObject, where you can write your configuration - see Arduino JSON
#### bool hideCritical
 - true/false. If true do not write critical information like passwords into the object, it will be used in public context. If false, you have to store your sensitive information, the result will be used i.E. for backup purposes and the user will be informed to take care about this.

### ✔ `void readConfigFrom(JsonObject &root)`
You can read your configuration from the JSON object and use it for further processing in your module
#### JsonObject &node
 - A JsonObject, from where you can pick up your configuration - see Arduino JSON.
### Hints:
- Check if the JSON Object contains the expected information and only to set, if available. If not use a default value (!).
To ease, you can use the library function **`LSC::setValue()`** functions from `<LSCUtils.h>` which will only set the value if available.
- For sensitive data like passwords, use a placeholder instead of the real value, if you get the flag `hideCritical`.
Check at the read sequence, if the sensitive value is the defined placeHolder and if yes ignore it. This is the case if the password requested from the frontend (hideCritical == true) and it is not changed by the user. In this case, the password will be still the placeholder token.

### How to use:

```class CLEDController : public IConfigHandler { 
public:     
	String ledName;     
	String ledPassword;      
	
	void writeConfigTo(JsonObject &o, bool hide) override {
	    o["name"] = ledName;
        if (!hide) o["password"] = ledPassword;
    }
          
    void readConfigFrom(JsonObject &o) override {
         ledName = o["name"] | "";
         ledPassword = o["password"] | "";
    } 
};```


## IStatusHandler
Has to be implemented when you want to offer module status.

This is used to send the status via a message broker or to a database and also to be able to display the status on Rest API's or a web frontend.

### ✔ `void writeStatusTo(JsonObject &oStatusNode)`
Write your status into the JSON Object
### Hints:
- never write sensitive information into the status (!)
### How to use:

```class CLEDController : public IStatusHandler { 
public:     
	String ledName;     
	String ledStatus;      
	
	void writeStatusTo(JsonObject &o) override {
	    o["name"] = ledName;
	    o["status"] = ledStatus;
    }
};```






