## :gear: CLightSwitch
The Light Switch is a module which supports you to handle a light / LED.
- set the brightnes
- wave the light
- blink the light

The Light Switch is based on the [COutputPinController](PinController#COutputPinController)

### Constructor
```
CLightSwitch oLightSwitch;
CLightSwitch oSW = new CLightSwitch(nPin, bLowLevelIsOff);
```

### Members

`void blink(ulOnMillis, ulOffMillis)`

> Is blinking the light. 

|param|type|description
|-- |-- |--
|ulOnMillis| unsigned long| On time of the blinking sequence in milliseconds.
|ulOffMillis| unsigned long| On time of the blinking sequence in milliseconds.

Example
````
// Will blink with 1 second on and 0.5 second off
while(1) {
   oLed.blink(1000,500);
}
````
***

`void wave(ulFadeInMillis, ulFadeOutMillis, ulOnMillis, ulOffMillis, nMaxLevelInPercent)`
> Waves the light in the defined period.

|param|type|description
|-- |-- |--
|ulFadeInMillis| unsigned long| Fade in time in milliseconds.
|ulFadeOutMillis| unsigned long| Fade out time in milliseconds.
|ulOnMillis| unsigned long| On time in milliseconds.
|ulOffMillis| unsigned long| Off time in milliseconds.
|nMaxLevelInPercent| integer| Max brightnes of ON in percent 0 - 100.

***
`void setBrightness(int nPercent)`
> Set the brightness of the light in percent.

***
`int getBrigthness()`
> gets the current brightness of the light in percent (0-100)








