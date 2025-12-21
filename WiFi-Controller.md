## :gear: CWiFiController
> The WiFi Controller offers a WiFi access point for initial setup and a WiFi client mode to operate inside existing networks.
As it is designed as a module inside the runtime library, you can configure the WiFi controller with the library config mechanism, which is the IConfigHandler interface.

- Access point mode - for initial setup and/or for standalone solution
- Client mode to join an existing network
- Configuration via the config interface and editable in WebGUI 
- Status via the status interface
- Fallback mode, if client can not connect to an existing network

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
               <tr><td>MSG_WIFI_SCAN_RESULT</td><td>JsonDocument</td><td>0</td><td>The WiFi scan result</td></tr>
            </table>
         </td>
      </tr>
      <tr>
         <td>Message Bus (listen)</td>
         <td>
             The module is listening on the Message Bus
             <table>
                <tr>
                   <td>MSG_WIFI_SCAN</td>
                   <td>-</td>
                   <td>-</td>
                   <td>Scan the Wifi for existing networks. Result will be sent with MSG_WIFI_SCAN_RESULT </td>
                </tr>
            </table>
         </td>
      </tr>
      <tr>
         <td>Configuration</td>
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

