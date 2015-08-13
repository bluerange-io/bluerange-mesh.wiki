## Unfinished tutorial, currently working on this :-)


This tutorial should guide anyone through the process of creating a new FruityMesh module.

### What is a Module
Modules are used to structure functionality that does not directly interfer with the mesh-logic. Modules extend the Module.cpp class. Each module has the possibility to save a **persistent configuration**. It can be loaded or unloaded and it is possible to decide which modules are part of the firmware during compile time. A module can choose to register a **UART listener** and react on commands, it can also **output to UART** for logging or communication purposes. It can also **send data packets** through the mesh and **receive data**.

Here is an overview of the handlers that it can use:
- **SystemEventHandler**: Routes the nrf-system events to every module
- **BleEventHandler**: Routes all ble_evt_t events to the module
- **ConnectionPacketReceivedEventHandler**: Delivers data that has been sent over the mesh
- **NodeStateChangedHandler**: Is called when the underlying mesh component changes states (discovery, sleep, ...)
- **TerminalCommandHandler**: Gets called when data is delivered over UART

### Creating a Ping module
I will now guide you through the steps to implement a simple module that can ping another node over the network and parse the response.

#### Step 1
First, clone the `TemplateModule.cpp` file from the `fruitymesh/src_templates` folder into `fruitymesh/src/modules/PingModule.cpp`, afterwards, do the same with `TemplateModule.h` but put it in the `fruitymesh/inc/` folder. You must of course refactor the Method names and some more variales, just use the search function and look out for the string "template" anywhere in those two files.

#### Step 2
Activate your module by instantiating it in the constructor of `fruitymesh/src/mesh/Node.cpp` right where all the other modules are instantiated. You might have to increase the MAX_MODULE_COUNT in `fruitymesh/config/Config.h`. Your PingModule Constructor needs a moduleID for instantiation. All module Ids are specified in the Config.h (enum moduleID) as well. You should add a new enum entry under the section "Custom modules", e.g. `PING_MODULE_ID=30010`.

My initialization for example looks like this:
```C++
activeModules[5] = new PingModule(moduleID::PING_MODULE_ID, this, cm, "PING", 6);
```
Pay attention to the storage slot id. it must not overlap with that of other modules or they will overwrite their persistent configurations.

You should also include the new `<PingModule.h>`.

#### Step 3
Now go ahead and try to compile the binary and flash it to a device. Connect via terminal and input **modules**. You should now see a list of modules and your new Ping module should be part of it

![terminal_modules](https://cloud.githubusercontent.com/assets/5893428/9249602/a74e7672-41c6-11e5-9529-74b3737b7b6d.PNG)

It does not do much yet, but we'll now start to add more functionality.

#### Step 4
Your PingModule does already overwrite a few of the methods in its base-class. One of these is the TerminalCommandHandler. We'll keep it simple for this tutorial and we'll only implement the ping command so that it can be triggered via a locally connected terminal. (It would also be possible to trigger a remote node to send a ping and communicate the result back to another node).

In the TerminalCommandHandler, add the following lines:
```C++
if(commandName == "PINGMOD"){
	//Get the id of the target node
	nodeID targetNodeId = atoi(commandArgs[0].c_str());
	logt("PINGMOD", "Trying to ping node %u", targetNodeId);
	
	//TODO: Send ping packet to that node
	
	return true;
}
```
The command name must be uppercase letters while the commandArgs are lowercase, this will be changed in the future.
You must include `<stdlib.h>` for this to work.

Next, flash it to your device again and watch if it reacts on your ping command. If it does not, make sure you are using the logtag "PINGMOD" and you are enabling the same logtag in your PingModule constructor.

![pingmod_1](https://cloud.githubusercontent.com/assets/5893428/9250078/982dae52-41ca-11e5-9a17-4112b9d210a6.PNG)

#### Step 5
Now that the module is reacting on our command, we want to send our ping packet. Because this is going to be a very simple message, we will use a predefined message format called `connPacketModuleRequest`. This packet is intended to be used by all messages that originate from modules. It has a special message header that contains the moduleId. This will ensure that they do not interfere with mesh messages or messages from other modules.

To keep our module messages organized, we'll add an enum that contains all of our messages in the `private:` section of our `PingModule.h` file:
```C++
enum PingModuleTriggerActionMessages{
	TRIGGER_PING=0
};
```
Next, we add the code that is responsible for sending this packet to the other node. The previously written code now looks like this:
```C++
if(commandName == "PINGMOD"){
	//Get the id of the target node
	nodeID targetNodeId = atoi(commandArgs[0].c_str());
	logt("PINGMOD", "Trying to ping node %u", targetNodeId);

	//Send ping packet to that node
	connPacketModuleRequest packet;
	packet.header.messageType = MESSAGE_TYPE_MODULE_TRIGGER_ACTION;
	packet.header.sender = node->persistentConfig.nodeId;
	packet.header.receiver = targetNodeId;

	packet.moduleId = moduleId;
	packet.data[0] = PingModuleTriggerActionMessages::TRIGGER_PING;


	cm->SendMessageToReceiver(NULL, (u8*)&packet, SIZEOF_CONN_PACKET_MODULE_REQUEST+1, true);

	return true;
}
```
