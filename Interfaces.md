## Interfaces
The runtime offers interfaces to ease the development of your modules...

* [IConfigHandler](#iconfighandler) - Read and Write the configuration of your module
* [IStatusHandler](#istatushandler) - Report the status of your module
* [IMessageEventReceiver](#imessageeventreceiver) - Receive message from other components and modules 

***

### IConfigHandler

> Implemented when you want to participate from the global config load sequence at boot time, a user config restore, to persistant save the configuration of the module in the memory or for a user backup job.

#### Members
`void writeConfigTo(JsonObject &node, bool hideCritical)`

> write the configuration of the module

|argument|type|description
|-- |-- |--
|node | JsonObject | Write your configuration data in this object (Arduino JSON)
|hideCritical | bool | If true, do not write critical information like passwords into the object, use placeholder instead. The date will be used in public context. If false, you have to store your sensitive information, the result will be used i.E. for backup purposes and the user will be informed to take care about this.

`void readConfigFrom(JsonObject &root)`

> Read the configuration date from the JSON object and use it for further processing in your module

|argument|type|description
|-- |-- |--
|node | JsonObject | Write your configuration data in this object (Arduino JSON)

#### Hints:
- Only store a value, if it is available in the JSON Object. Otherwise leave it unchanged.
To ease, you can use the library function **`LSC::setValue()`** functions from **`<LSCUtils.h>`**.
- If the flag `hideCrital` is true, use a placeholder for sensitive information like passwords instead of the real value.
At the read sequence check if the sensitive value is your placeHolder and if yes ignore it.


#### How to use:

```
class CLEDController : public IConfigHandler { 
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
};
```

***
### IStatusHandler

> You can implement this interface if your module offers status information.
>
> If you are using the message broker module, the status will be requested on a regular time by this module and will be sent to the message broker service. Also the web frontend or an REST API will request the status via this inerface.

`void writeStatusTo(JsonObject &oStatusNode)`
> Write your status into the JSON Object

|argument|type|description
|-- |-- |--
|node | JsonObject | Write your status info in this object (Arduino JSON)


#### Hints:
- never write sensitive information into the status (!)

#### How to use:

```
class CLEDController : public IStatusHandler { 
public:     
	String ledName;     
	String ledStatus;      
	
	void writeStatusTo(JsonObject &o) override {
	    o["name"] = ledName;
	    o["status"] = ledStatus;
    }
};
```






