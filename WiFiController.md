## :gear: CWiFiController
> The WiFi Controller offers a WiFi access point for initial setup and a WiFi client mode to operate inside existing networks.
As it is designed as a module inside the runtime library, you can configure the WiFi controller with the library config mechanism, which is the IConfigHandler interface.

- Access point mode - for initial setup and/or for standalone solution.
- Client mode to join an existing network.
- Configuration via the IConfigHandler interface, editable in WebGUI.
- Status via the IStatusHandler interface.
- Supports the IMessageEventReceiver interface.
- Fallback mode, if client can not connect to an existing network.

### Setup
As the WiFiController is a module, it uses the framework interfaces
- IStatusHandler
- IConfigHandler
- IMessageEventReceiver (Default: automatic registration at Global Message Bus)

The global application object `Appl` is asked for the hostname to use.

```
#include <WiFiController.h>

CWiFiControlle oWiFiController;

void setup() {

   // Register the wifi controller to connect the configuration section "wifi"
   Appl.addConfigHandler("wifi",&oWiFiController);
 
   // Register the wifi controller so it will be part of the status requests
   Appl.addStatusHandler("wifi",&oWiFiController);

   ...
   // initialize the rest of the application and ask the application to load the configuration
   Appl.init(APP_NAME,APP_VERSION);  
   bool bUseConfigData = Appl.readConfigFrom(CONFIG_FILE);
   ...

    // Initialize and start the WiFi with config if available
    oWiFiController.startWiFi(bUseConfigData);
}

```

### Messages used

<table>
   <thead>
      <tr><th>:gear: Using</th><th>Supports</th>
   </thead>
   <tbody>
      <tr>
         <td>Message Bus (send)</td>
         <td>
            Sends via the Application Message Bus
            <table>
               <tr><td>MSG_WIFI_STARTING</td><td>-null-</td><td>WIFI_ACCESS_POINT_MODE</td><td>Access point will be started</td></tr>
               <tr><td>MSG_WIFI_CONNECTED</td><td>-null-</td><td>WIFI_ACCESS_POINT_MODE</td><td>Access point is up and running</td></tr>
               <tr><td>MSG_WIFI_STARTING</td><td>-null-</td><td>WIFI_STATION_MODE</td><td>Try to join WiFi network</td></tr>
               <tr><td>MSG_WIFI_CONNECTED</td><td>-null-</td><td>WIFI_STATION_MODE</td><td>WiFi network joined</td></tr>
               <tr><td>MSG_WIFI_ERROR</td><td>-null-</td><td>wl_status_t</td><td>The WiFi error code</td></tr>
               <tr><td>MSG_WIFI_DISABLING</td><td>-null-</td><td>0</td><td>The WiFi will be disabled</td></tr>
               <tr><td>MSG_WIFI_DISABLED</td><td>-null-</td><td>0</td><td>The WiFi is disabled now</td></tr>
               <tr><td>MSG_WIFI_SCAN_RESULT</td><td>JsonDocument</td><td>0</td><td>The WiFi scan result<br/>(Also answer to MSG_WIFI_SCAN)</td></tr>
            </table>
         </td>
      </tr>
      <tr>
         <td>Message Bus (listen)<br/>(IMessageEventReceiver)</td>
         <td>
             The module is listening on the Message Bus
             <table>
                <tr>
                   <td>MSG_WIFI_SCAN</td>
                   <td>-</td>
                   <td>-</td>
                   <td>Scan the Wifi for existing networks. Result will be sent with MSG_WIFI_SCAN_RESULT</td>
                </tr>
            </table>
         </td>
      </tr>
    </tbody>
</table>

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
            <tr><td>ap_mode</td><td>bool</td><td>Access Point mode (true) or Station mode (false)</td></tr>
            <tr><td>fallback</td><td>bool</td><td>Fallback mode is activated (true)</td></tr>
            <tr><td>ap_ssid</td><td>string</td><td>SSID of the Access Point network</td></tr>
            <tr><td>ap_pwd</td><td>string</td><td>Password of the Access Point network</td></tr>
            <tr><td>ap_hide</td><td>bool</td><td>The Access Point network will be hidden (true) or visible (false)</td></tr>
            <tr><td>ap_channel</td><td>int</td><td>The Access Point channel for the network</td></tr>
            <tr><td>ap_ipaddress</td><td>string (ip)</td><td>The Access Point ip address</td></tr>
            <tr><td>ap_subnet</td><td>string (ip)</td><td>The subnet mask of the Access Point network</td></tr>
            <tr><td>ssid</td><td>string</td><td>The ssid of the network to be joined</td></tr>
            <tr><td>wifi_pwd</td><td>string</td><td>The password of the network to be joined</td></tr>
            <tr><td>bssid</td><td>string (mac)</td><td>The mac address of the network node (to force on this node)</td></tr>
            <tr><td>dhcp</td><td>bool</td><td>Using DHCP (true) when joining the network or use static ip addresses (false)</td></tr>
            <tr><td>ipaddress</td><td>string (ip)</td><td>The ip address to use, when static address is selected</td></tr>
            <tr><td>subnet</td><td>string (ip)</td><td>The subnet mask to use, when static address is selected</td></tr>
            <tr><td>gwip</td><td>string (ip)</td><td>The ip address of the gateway, when static address is selected</td></tr>
            <tr><td>dnsip</td><td>string (ip)</td><td>The ip address of the dns service, when static address is selected</td></tr>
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
               <tr><td>accesspoint</td><td>bool</td><td>Device is in Access Point mode (true)</td></tr>
               <tr><td>stationmode</td><td>bool</td><td>Device is in Station mode (true)</td></tr>
               <tr><td>isConnected</td><td>bool</td><td>Device is connected to a WiFi (true)</td></tr>
               <tr><td>startTime</td><td>unsigned long</td><td>Start time in milliseconds</td></tr>
               <tr><td>stopTimpe</td><td>unsigned long</td><td>Stopped since in milliseconds</td></tr>
               <tr><td>restartTime</td><td>unsigned long</td><td>Restart time in milliseconds</td></tr>
               <tr><td>onlineTime</td><td>unsigned long</td><td>Online time in milliseconds</td></tr>
               <tr><td>ssid</td><td>string</td><td>The current ssid (Access Point and Station mode)</td></tr>
               <tr><td>mac</td><td>string (mac)</td><td>The mac address of the device</td></tr>
               <tr><td>dns</td><td>string (ip)</td><td>The current dns address (Station mode only)</td></tr>
               <tr><td>ip</td><td>string (ip)</td><td>The current ip address</td></tr>
               <tr><td>gateway</td><td>string (ip)</td><td>The current gateway address</td></tr>
               <tr><td>netmask</td><td>string (ip)</td><td>The current net mask</td></tr>
               <tr><td>hostname</td><td>string</td><td>The current hostname of the device</td></tr>
               <tr><td>rssi</td><td>int8_t</td><td>The current signal strength of the WiFi network</td></tr>
            </table>
         </td>
      </tr>
   </tbody>
</table>

### Web GUI Page
> To use, include the page "WiFi" from the library into your project

<img width="819" height="525" alt="WiFi-Screen" src="https://github.com/user-attachments/assets/b0ddd0d0-250b-435a-bd98-7f8d96396af0" />
