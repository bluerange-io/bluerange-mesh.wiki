FruityMesh consists of a number of different Modules, some of them deliver core functionality and some of them can be individually programmed by any developer for a specific use-case. This page provides an overview over the existing modules and their functionality.


### Advertising Module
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
uart_module_set_config 45 adv 0A:00:01:01:64:00:01:00:F1:02:01:06:1A:FF:4C:00:02:15:B9:40:7F:30:F5:F8:46:6E:AF:F9:25:55:6B:57:FE:6D:00:2D:00:01:D0:00
```
This configuration message is built according to the `AdvertisingModuleConfiguration` that is specified in `AdvertisingModule.h`.


### ScanningModule
#### Purpose
The Scanning module should be configurable with a number of filters that allow it to scan for advertising messages from other devices. These could be Smartphones or other BLE devices. Once such a message is scanned, it is processed and reported according to the filter rules which could be: Count the total number of scanned messages, report any found message, ...

#### Functionality
Currently, the ScanningModule is fairly limited and will only listen for a specific advertising message where bytes 4-7 are 06:09:44:55. All such packets will be counted together with their RSSI and will be reported every few seconds.

#### Usage
To activate the module on node ID 45, you can send the following command:
```C++
//Activate scan module on node 45 (deactivate with 0 as last parameter)
uart_module_set_active 45 scan 1
```
It is also possible to set the reporting interval with the uart_module_set_config command.

## StatusReporterModule
#### Purpose
This module should report the node's status according to a configured interval. Furthermore, it provides methods for directly requesting the status and for requesting the connected nodes.

#### Functionality
Some of the methods are:
```C++
//Request the status from all nodes in the network
uart_module_trigger_action 0 status get_status
```
```C++
//Switch all leds in the network on (or off)
uart_module_trigger_action 0 status led on
```
```C++
//Retrieve the connections from all nodes in the network
uart_module_trigger_action 0 status get_connections
```

## Enrollment Module
#### Purpose
When a new node is flashed, it might not have a node id assigned or it might have a random one. The enrollment module should allow to send an enrollment to that node that contains the networkId, nodeId and the network key, which is used for future implementations. This should later be possible by using the chipId for example or in a way that a node requests an enrollment with a random handle.

#### Functionality
The enrollment module can currently send an enrollment to a node with the following command:
```C++
//Enroll node with id 45 to have a new nodeID of 1 and a network id of 2
uart_module_trigger_action 45 enroll enroll 1 2
```
The receiving node will parse the enrollment and save it to persistent storage.