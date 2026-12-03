# :gear: CBatteryMeasure

> Module to measure the battery voltage on an analog pin.

The ADC is only read in the application loop (`dispatch()`), every `BATTERY_MEASURE_INTERVAL` ms, as the average of
`BATTERY_MEASURE_SAMPLES` readings. Status, config and Home Assistant callbacks use the cached value.
This also avoids frequent ADC reads on the ESP8266, which disturb the WiFi connection.

## Setup

`CBatteryMeasure` is an [ApplModule](Interfaces#imodule-and-applmodule) and an
[IHomeAssistantComponent](MQTTController#home-assistant).

```cpp
#include <BatteryMeasure.h>

// Battery on port A0 (D1 Mini); 4.4 V correspond to the max. ADC value
CBatteryMeasure oBattery(A0, 4.4);

void setup() {
    // Register as module "bat" - configuration, status and loop (measurement)
    Appl.registerModule("bat", &oBattery);

    // Optional: voltage sensor in Home Assistant
    oMQTT.registerHomeAssistantComponent("bat", &oBattery);
}
```

> The module must be registered on the message bus (`registerModule()`), otherwise no measurement takes place.

## Constructor

`CBatteryMeasure(int nPin, float fCalcFactor = 4.2)`

| Name | Type | Description |
| --- | --- | --- |
| nPin | int | Pin where the battery is connected. Wemos D1 Mini: `A0`. |
| fCalcFactor | float | Voltage that corresponds to the max. ADC value - including the resistor divider. Default `4.2` (3.7 V LiIon cell). Try what is the best value for your board. |

## Members

`bool isBatteryAvailable()`
> Returns `true`, if a battery could be detected (raw value above ~10% of the ADC range).

***

`int getRawMeasureData()`
> Returns the last measured (averaged) raw value of the pin. If no measurement was done yet, the pin is read now.

***

`float getVoltage(int nDigits = -1)`
> Returns the voltage of the battery, `0.0` if no battery is detected.
> The voltage is calculated as `raw / (ADC max + 1) * fCalcFactor`.

| Name | Type | Description |
| --- | --- | --- |
| nDigits | int | Number of decimals in the result (max. 6). `-1` = no rounding. |

***

`void dispatch()`
> Measures periodically - called by the application loop.

## Configuration fields

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `calcFactor` | float | constructor value | Factor to calculate the voltage (must be > 0) - see `getVoltage()` |

## Status information

| Key | Type | Description |
| --- | --- | --- |
| `volt` | float | Current voltage (2 decimals) |
| `available` | bool | A battery is detected |
| `raw` | int | Raw ADC value (`STATUS_LEVEL_INFO` and higher) |

## Home Assistant

Component `bat-volt`: a voltage sensor (V) with the value `{{ value_json.<name>.volt }}`.

## Preprocessor definitions

| Definition | Default | Description |
| --- | --- | --- |
| `BATTERY_ADC_MAX_VALUE` | ESP32: `4095`, ESP8266: `1023` | Max. raw value of `analogRead()` |
| `BATTERY_MEASURE_INTERVAL` | `5000` | Interval between two measurements (ms) |
| `BATTERY_MEASURE_SAMPLES` | `4` | Number of ADC samples averaged per measurement |
