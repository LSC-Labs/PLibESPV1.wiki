## :gear: CMQTTController
> A MQTT client to send and receive messages from a MQTT service like mosquito.


<table>
   <tr><th>:gear: Using</th><th>Supports</th></tr>
   <tbody>
      <tr>
         <td>Message Bus (send)</td>
         <td>Sends via the Application Message Bus
            <table>
               <tr>
                   <td>MSG_MQTT_MSG_RECEIVED</td>
                   <td>**pMessage (void *)**<br/>
                       pointer to the message received<br/>
                       => will be released, when the message is out of scope,<br/>
                       copy the needed data if you want to keep them.
                   </td>
                   <td>**nTotalBytes (int)**<br/><br/> size of the message received</td>
               </tr>
            </table>
         </td>
      </tr>
      <tr>
         <td>Message Bus (listen)<br/>(IMessageEventReceiver)</td>
         <td>Receives via the Application Message Bus
            <table>
               <tr>
                   <td>MSG_MQTT_SEND_JSONOBJ</td>
                   <td>**(JsonObject *)pMessage**<br/>Pointer to a valid Json Object</td>
                   <td>-</td>
               </tr>
            </table>
         </td>
      </tr>
      <tr>
         <td>Configuration<br/><IConfigHandler></td>
         <td>
          <table>
            <tr><td>enabled</td><td>bool</td><td>MQTT client is enabled (true)</td></tr>
            <tr><td>host</td><td>string</td><td>Hostname or ip address of the MQTT service</td></tr>
            <tr><td>user</td><td>string</td><td>if set, the technical user to connect to the MQTT service</td></tr>
            <tr><td>passwd</td><td>string</td><td>The password of the technical user</td></tr>
            <tr><td>topic</td><td>string</td><td>The topic to publish/listen on the MQTT service</td></tr>
          </table>
         </td>
      </tr>
   </tbody>
</table>

***

