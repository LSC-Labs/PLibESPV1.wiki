## CBatteryMeasure
> Module to measure the battery status
Is using the runtime to get the necessary parameters and to send the status.


### Setup
As the BatteryMeasure is a module, it uses the framework interfaces
- IStatusHandler
- IConfigHandler
```
#include <BatteryMeasure.h>

// Battery is on port A0 (D1 Mini) and uses the calc factor 4.4
CBatteryMeasure oBattery(A0,4.4);

void setup() {
   // Register the Battery Measure with name "bat" to enable configuration
   Appl.addConfigHandler("bat",&oBattery);
 
   // Register the Battery Measure to enable status infos in section "bat"
   Appl.addStatusHandler("bat",&oBattery);
}

```

### Configuration fields

<table>
   <thead>
      <tr><th>:gear: Using</th><th>Supports</th>
   </thead>
   <tbody>
      <tr>
         <td>Configuration<br/>(IConfigHandler)</td>
         <td>
           <table>
              <tr>
                 <td>calcFactor</td><td>float</td>
                 <td>Factor to calculate the power of the battery - default is `4.2`.<br/>@see getVoltage()</td>
              </tr>
           </table>
         </td>
      </tr>
   </tbody>
</table>

### Status information
<table>
   <thead>
      <tr><th>:gear: Using</th><th>Supports</th>
   </thead>
   <tbody>
      <tr>
         <td>Status<br/>(IStatusHandler)</td>
         <td>The module offers status information
            <table>
               <tr><td>volts</td><td>float</td><td>The current voltage</td></tr>
            </table>
         </td>
      </tr>
   </tbody>
</table>

### Constructor
`CBatteryMeasure(int nPin, float fCalcFactor )`

| Name     | Type    | Description |
| -------- |:-------:|:----- |
| nPin | int | Number of the pin, where the battery is connected. Wemos D1 Mini (>2) the A0 port is used |
| fCalcFactor | float | As the measure is 0-100%, this is the factor to calc the battery. Default is 4.2, which means, if the measure is 100%, the battery has 4.2 volt. Try what's your best value here.|

### Members

`bool  isBatteryAvailable()`
> Returns true if a battery could be detected (at least the level of the desired pin is above 100)
***

`int getRawMeasureData()`
> Returns the raw data of the desired pin.
***

`float getVoltage(int nDigits)`
> Returns the voltage of the battery corrected to the expected digits.
> The voltage will be calculated by using the factor, defined in the constructor.

|Name |Type | Description
|-- |-- |--
|nDigits | int | Number of digits in the result.
