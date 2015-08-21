## LED codes
When a node is plugged into power, it will first try to communicate via UART. If no communication is detected for some time, it will boot and blink its red LED which means that it is not connected to any mesh. When two nodes connect to each other, they do a handshake which is signaled by a green LED. Every connection is signaled as a short blink before a longer pause. Connections with finished handshake are blue. (This is only true for the nRF51 Dongle, LEDs on other boards may vary).

## Terminal Commands
Any Class can implement the TerminalListener Interface and register itself with the Terminal. The Handler will be called as soon as the user enters a command. This is both used for user commands and for machine to machine communication. Commands are case insensitice. Some of the commands are:

- **reset**: Reboot the system
- **startterm**: Displays a prompt and echos back the user's input (default). Backspace is supported
- **stopterm**: Disables logging and is used for communication with a control application
- **status**: Displays the node's status, including its connections
- **stat**: Displays a single line status
- **bufferstat**: Displays the contents of the JOIN_ME buffer which is filled with discovery packets from surrounding nodes
- **data [sink | hop | broad]**: Sends a test-data message either to the closest sink, one hop or as a broadcast
- **discovery [high | low | off]**: Switches to a specific discovery state
- **stop/start**: Disable/Enable the node's state machine
- **connect [nodeId]**: Connect to a specific node if its address has been specified under testDevices
- **disconnect [0 | 1 | 2 | 3]**: Disconnects an active connection with the given id
- **heap**: Show information about the used heap size
- **yousink**: Configure a node to identify itself as a data endpoint (will not send an update message through the network)
- **loss**: Increment the connection loss counter for debugging when it is not saved persistently.
- **debug all** : Toggles logging of all messages, no matter what their tag is
- **debug none**: Disables logging completely
- **debug [tagname]**: Toggle filtering of the given tag
- **debugtags**: Display all current debug tags
- **send [r | u | b] [#]**: Send an even number of messages reliable / unreliable or both to all nodes in the mesh
- **settime [unix timestamp]**: Sets the time for the current node
- **sendtime**: Broadcasts the current time over the mesh
- **gettime**: Displays the current time


## Control Commands
There are a number of commands that are intended to be used with a control application. They will always return answers as JSON strings.

FruityMesh is structured in Modules. A detailed listing of all available modules and their functionality can be found on the **[[Modules]]** page.