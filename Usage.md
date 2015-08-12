## LED codes
When a node is plugged into power, it will first try to communicate via UART. If no communication is detected for some time, it will boot and blink its red LED which means that it is not connected to any mesh. When two nodes connect to each other, they do a handshake which is signaled by a green LED. Every connection is signaled as a short blink before a longer pause. Connections with finished handshake are blue. (This is only true for the nRF51 Dongle, LEDs on other boards may vary).

## Terminal Commands
Any Class can implement the TerminalListener Interface and register itself with the Terminal. The Handler will be called as soon as the user enters a command. This is both used for user commands and for machine to machine communication. Commands are case insensitice. Some of the commands are:

- **RESET**: Reboot the system
- **STARTTERM**: Displays a prompt and echos back the user's input (default). Backspace is supported
- **STOPTERM**: Disables logging and is used for communication with a control application
- **STATUS**: Displays the node's status, including its connections
- **STAT**: Displays a single line status
- **BUFFERSTAT**: Displays the contents of the JOIN_ME buffer which is filled with discovery packets from surrounding nodes
- **DATA [sink | hop | broad]**: Sends a test-data message either to the closest sink, one hop or as a broadcast
- **DISCOVERY [HIGH | LOW | OFF]**: Switches to a specific discovery state
- **STOP/START**: Disable/Enable the node's state machine
- **CONNECT [nodeId]**: Connect to a specific node if its address has been specified under testDevices
- **DISCONNECT [0 | 1 | 2 | 3]**: Disconnects an active connection with the given id
- **HEAP**: Show information about the used heap size
- **YOUSINK**: Configure a node to identify itself as a data endpoint (will not send an update message through the network)
- **LOSS**: Increment the connection loss counter for debugging when it is not saved persistently.
- **DEBUG ALL** : Toggles logging of all messages, no matter what their tag is
- **DEBUG NONE**: Disables logging completely
- **DEBUG [tagname]**: Toggle filtering of the given tag
- **DEBUGTAGS**: Display all current debug tags
- **SEND [R | U | B] [#]**: Send # messages reliable / unreliable or both to all nodes in the mesh

## Control Commands
There are a number of commands that are intended to be used with a control application. They will always return answers as JSON strings.

##### uart_module_trigger_action
Sends the specified nodeID a message to trigger a command in one of its modules.
> **uart_module_trigger_action [nodeID  | "this"] [module name] [command]**

<pre>
uart_module_trigger_action 45 STATUS led on => Switch on the LED for node 45
uart_module_trigger_action 0 STATUS led off => Switch off LEDs for all connected nodes
uart_module_trigger_action 0 STATUS get_connections => get connections from all nodes
</pre>

##### uart_module_set_config
Sends a new module configuration to any node. This configuration is sent as a hex string. The resulting binary configuration will be copied to the module-configuration-struct of the specified module.


<pre>
uart_module_set_config 0 ADV 0A:00:01:01:64:00:01:00:F1:02:01:06:1A:FF:4C:00:02:15:B9:40:7F:30:F5:F8:46:6E:AF:F9:25:55:6B:57:FE:6D:00:01:00:02:D0:00 => Tells all connected nodes to broadcast an iBeacon message with the Estimote UUID, the major of 1, minor of 2 and a calibrated RSSI of -48
</pre>

- **UART_GET_STATUS**: Returns a status json
- **UART_SET_CAMPAIGN [small message]**: sets a user specified scan response
- **UART_GET_CONNECTIONS**: Queries all connected nodes for their connections and returns all received data
- **UART_MODULE_SET_ACTIVE [nodeID | this] [module name] [1 | 0]**: Enables or disables a module by name
- **UART_MODULE_SET_CONFIG [nodeID | this] [module name] [config as hex string]**: Overwrites the module config with a hex string in the format ##:##:(...):##:##
- **UART_MODULE_GET_CONFIG [nodeID | this] [module name]**: Retrieves the module config as a hex string
