## The Message Bus
> The message bus is a central component, it coordinates the communication between modules based on messages.
> You have to implement only one Interface to be able to receive messages from all modules and components without the need of implementing a lot of specialized interfaces.

### Message 
> A message is of the format
- The sender, the object that is sending the message (or null, if it's from a static function)
- Unique message id
- The message object (pointer)
- Detail information


### How are messages processed
- A module has to be registered on the message bus as "receiver" i.E with `Appl.MsgBus.registerEventReceiver(this)`
- When a message has to be delivered, all registered receivers will be asked to process the message (except the message sender)
- The receiver will be asked in the sequence they are registered.
- Each receiver has the possibility to react on the message by returning status codes and inform the sender.

|Status code| meaning
|-- |--
|EVENT_MSG_RESULT_OK| The processing was ok, continue with the next receiver
|EVENT_MSG_RESULT_WARN| The processing has raised warnings, continue with the next receiver
|EVENT_MSG_RESULT_ERROR| The processing has raised errors, continue with the next receiver
|EVENT_MSG_RESULT_STOP_PROCESSING| The processing will result in inconsistent state, stop the processing.
|EVENT_MSG_CALL_AGAIN_WHEN_ALL_OK| The processing is accepted but not processed. Inform all receivers known and if all receivers raises EVENT_MSG_RESULT_OK, call this receiver again.


### React on a message
- Check the message id and process if the message is in your scope otherwise ignore the message.
- If a message is sent from a interrupt handler, don't wast time (i.E. when a button is pressed). In this case store the status and make an own `dispatch()` function to operate on the result, like sending data to a message broker or a database.
- Tell the message handler, if you are satisfied, you want to break down the communication, or you need a call back after finishing.

