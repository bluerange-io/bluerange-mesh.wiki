FruityMesh consists of a number of different Modules, some of them deliver core functionality and some of them can be individually programmed by any developer for a specific use-case. This page provides an overview over the existing modules and their functionality. Some of the commands can be prefixed with an optional requestHandle that is then acknowledged once the command has finished.

## General
All modules share a set of commands for loading and retrieving their configuration, for activating and deactivating them and for triggering actions. These are:

#### get_modules
This command queries a number of nodes in the network for a list of their available modules.
```C++
//Queries node 45 for its modules
get_modules 45
```

#### set_config
Sends a new module configuration to any node. This configuration is sent as a hex string. The resulting binary configuration will be copied to the module-configuration-struct of the specified module.
```C++
//Load a new configuration on a node and save it, shorthand notation is: setconf
set_config [nodeID  | "this"] [module name] [hex-string]

//Example: Tell all connected nodes to broadcast an iBeacon message with the Estimote UUID, the major of 1, minor of 2 and a calibrated RSSI of -48:
set_config 0 adv 0A:00:01:01:64:00:01:00:F1:02:01:06:1A:FF:4C:00:02:15:B9:40:7F:30:F5:F8:46:6E:AF:F9:25:55:6B:57:FE:6D:00:01:00:02:D0:00
```
#### get_config
Prints the configuration of a specific module
```C++
//Display the current module configuration, shorthand notation is: getconf
get_config [nodeID  | "this"] [module name]

//Print the configuration from the current node's advertising module
get_config this adv
```
#### set_active
Activates or deactivates a specific module.
```C++
//Activate of deactivate a module, shorthand notation is: setactive
set_active [nodeID | "this"] [module name] [on | off]

//Examples
set_active 0 scan on //activates the scan module
set_active 0 adv off //deactivates the advertising module
```

#### get_plugged_in
Will only be answered by the node that is connected to the terminal. Returns its nodeId and serial
```C++
get_plugged_in
```


#### action
Sends the specified nodeID a message to trigger a command in one of its modules.
```C++
//Trigger some module action, shorthand notation is: action
action [nodeID  | "this"] [module name] [command]

//Examples
action 45 io led on //Switch on the LED for node 45
action 0 io led off //Switch off LEDs for all connected nodes
action 0 status get_device_info //Get connections from all nodes
action 0 status get_status //Get connections from all nodes
```
## Advertising Module
#### Purpose
This module should allow the user to configure a number of advertising message over the mesh that are sent periodically. This allows us to send iBeacon messages, EddyStone messages and other custom advertising messages.

#### Functionality
The advertising module is configured through setting the persistent configuration. Currently, it only allows one message to be broadcastet at a time and does not cycle through different messages.

#### Usage
Load a new configuration for **nodeID 45** with the following values:
- **moduleActive:** true
- **advertisingInterval:** 100 ms
- **advertising message type:** iBeacon
 - **UUID:** B9407F30-F5F8-466E-AFF9-25556B57FE6D
 - **major:** 45
 - **minor:** 1
 - **calibratedRSSI:** -48
```C++
set_config 45 adv 0A:00:01:01:64:00:01:00:F1:02:01:06:1A:FF:4C:00:02:15:B9:40:7F:30:F5:F8:46:6E:AF:F9:25:55:6B:57:FE:6D:00:2D:00:01:D0:00
```
This configuration message is built according to the `AdvertisingModuleConfiguration` that is specified in `AdvertisingModule.h`.


## ScanningModule
#### Purpose
The Scanning module should be configurable with a number of filters that allow it to scan for advertising messages from other devices. These could be Smartphones or other BLE devices. Once such a message is scanned, it is processed and reported according to the filter rules which could be: Count the total number of scanned messages, report any found message, ...

#### Functionality
Currently, the ScanningModule is fairly limited and will only listen for a specific advertising message where bytes 4-7 are 06:09:44:55. All such packets will be counted together with their RSSI and will be reported every few seconds.

#### Usage
To activate the module on node ID 45, you can send the following command:
```C++
//Activate scan module on node 45 (deactivate with off as last parameter)
set_active 45 scan on
```
It is also possible to set the reporting interval with the set_config command.

## StatusReporterModule
#### Purpose
This module should report the node's status according to a configured interval. Furthermore, it provides methods for directly requesting the status and for requesting the connected nodes.

#### Functionality
Some of the methods are:
```C++
//Request the full device info from all nodes in the network
action 0 status get_device_info
```
```C++
//Request the status from all nodes in the network
action 0 status get_status
```
```C++
//Retrieve the connections from all nodes in the network
action 0 status get_connections
```
```C++
//Return nearby nodes from the JOIN_ME buffer
action 0 status get_nearby
```

## IO Module
#### Purpose
Driving and configuring all GPIOs. E.g. toggling an LED, a motor or reading values from a sensor.

#### Functionality
The IO module is still in its beginnings and can only toggle individual pins to either a high or low signal.
```C++
//Configure Pins 21 and 22
action 0 io pinset 21 high 22 low
```
```C++
//Switch all leds in the network on (or off)
action 0 io led on
```

## Enrollment Module
#### Purpose
When a new node is flashed, it might not have a node id assigned or it might have a random one. The enrollment module should allow to send an enrollment to that node that contains the networkId, nodeId and the network key, which is used for future implementations. This should later be possible by using the chipId for example or in a way that a node requests an enrollment with a random handle.

#### Functionality
The enrollment module can currently send an enrollment to a node with the following command:
```C++
//Enroll a node identified by its serial as nodeid 45 in network 1
action 0 enroll serial BBSS8 45 1
```
```C++
//Enroll node with id 45 to have a new nodeID of 1 and a network id of 2
action 45 enroll nodeid 1 2
```
The receiving node will parse the enrollment and save it to persistent storage.

## Debug Module
#### Purpose
The Debug module should contain methods for debugging the network and for triggering Debug-specific tasks.

#### Functionality
```C++
//Receiving nodes will reset within a few seconds
action 0 debug reset
```