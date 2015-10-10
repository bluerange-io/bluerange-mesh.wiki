This tutorial should guide anyone through the process of creating a new FruityMesh module. We'll implement a PingModule that allows us to ping a node and get its response. You'd normally implement ping functionality into the StatusReporterModule, which is where it belongs, but the use-case acts as a good and easy example for building your own module. You can find the finished files in the folder `fruitymesh/src_examples/` or you can just follow the tutorial.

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
First, clone the `TemplateModule.cpp` file from the `fruitymesh/src_examples` folder into `fruitymesh/src/modules/PingModule.cpp`, afterwards, do the same with `TemplateModule.h` but put it in the `fruitymesh/inc/` folder. You must of course refactor the Method names and some more variales, just use the search function and look out for the string "template" anywhere in those two files.

#### Step 2
Activate your module by instantiating it in the constructor of `fruitymesh/src/mesh/Node.cpp` right where all the other modules are instantiated. You might have to increase the MAX_MODULE_COUNT in `fruitymesh/config/Config.h`. Your PingModule Constructor needs a moduleID for instantiation. All module Ids are specified in the Config.h (enum moduleID) as well. You should add a new enum entry under the section "Custom modules", e.g. `PING_MODULE_ID=30010`.

My initialization for example looks like this:
```C++
activeModules[6] = new PingModule(moduleID::PING_MODULE_ID, this, cm, "ping", 7);
```
Pay attention to the storage slot id. It must not overlap with that of other modules or they will overwrite their persistent configurations.

You should also include the new `<PingModule.h>`.

Add the following line to the make file in order to include the Ping module
```C++
CPP_SOURCE_FILES += ./src/modules/PingModule.cpp
```

#### Step 3
Now go ahead and try to compile the binary and flash it to a device. Connect via terminal and input **modules**. You should now see a list of modules and your new Ping module should be part of it

![terminal_modules](https://cloud.githubusercontent.com/assets/5893428/9249602/a74e7672-41c6-11e5-9529-74b3737b7b6d.PNG)

It does not do much yet, but we'll now start to add more functionality.

#### Step 4
Your PingModule does already overwrite a few of the methods in its base-class. One of these is the TerminalCommandHandler. We'll keep it simple for this tutorial and we'll only implement the ping command so that it can be triggered via a locally connected terminal. (It would also be possible to trigger a remote node to send a ping and communicate the result back to another node).

In the TerminalCommandHandler, add the following lines to the beginning of the function:
```C++
if(commandName == "pingmod"){
	//Get the id of the target node
	nodeID targetNodeId = atoi(commandArgs[0].c_str());
	logt("PINGMOD", "Trying to ping node %u", targetNodeId);
	
	//TODO: Send ping packet to that node
	
	return true;
}
```
The command name and command arguments should be in lowercase letters to be consistent with other commands.
You must include `<stdlib.h>` so that the atoi method works.

Next, flash it to your device again and watch if it reacts on your pingmod command. If it does not, make sure you are using the logtag "PINGMOD" and you are enabling the same logtag in your PingModule constructor.

![pingmod_1](https://cloud.githubusercontent.com/assets/5893428/9250078/982dae52-41ca-11e5-9a17-4112b9d210a6.PNG)

#### Step 5
Now that the module is reacting on our command, we want to send our ping packet. Because this is going to be a very simple message, we will use a predefined message format called `connPacketModuleAction`. This packet is intended to be used for triggering actions and for responding to these triggers. It has a special message header that contains the moduleId and an actionType. This will ensure that they do not interfere with mesh messages or messages from other modules.

To keep our module messages organized, we'll add an enum that contains all of our messages in the `private:` section of our `PingModule.h` file:
```C++
enum PingModuleTriggerActionMessages{
	TRIGGER_PING=0
};
```
Next, we add the code that is responsible for sending this packet to the other node. The previously written code now looks like this:
```C++
if(commandName == "pingmod"){
	//Get the id of the target node
	nodeID targetNodeId = atoi(commandArgs[0].c_str());
	logt("PINGMOD", "Trying to ping node %u", targetNodeId);

	//Send ping packet to that node
	connPacketModuleAction packet;
	packet.header.messageType = MESSAGE_TYPE_MODULE_TRIGGER_ACTION;
	packet.header.sender = node->persistentConfig.nodeId;
	packet.header.receiver = targetNodeId;

	packet.moduleId = moduleId;
	packet.actionType = PingModuleTriggerActionMessages::TRIGGER_PING;
	packet.data[0] = 123;


	cm->SendMessageToReceiver(NULL, (u8*)&packet, SIZEOF_CONN_PACKET_MODULE_ACTION + 1, true);

	return true;
}
```
This code defines a new instance of the connPacketModuleAction struct and fills the packet header with the correct information. It is a trigger_action message that is generally meant for all messages that originate from a module which will trigger an action in the same module on another node. The action that should be triggered is written in the actionType field. Some more data '123' is transmitted for illustration purpose.
The ConnectionManager (cm) will handle the transmission of this packet, it will copy the packet to its buffer and queue the packet transmission. It is important to pass the size of the packet. + 1 means that we have used one additional byte in the data segment. The last parameter is used to specify that this packet should be transmitted by using BLE-acknowledged packet transmission (WRITE_REQ).

#### Step 6
Next, we want to see if the packet arrived at its destination, we'll need to implement the ConnectionPacketReceivedEventHandler in our PingModule which looks like this:
```C++
void PingModule::ConnectionPacketReceivedEventHandler(connectionPacket* inPacket, Connection* connection, connPacketHeader* packetHeader, u16 dataLength)
{
	//Must call superclass for handling
	Module::ConnectionPacketReceivedEventHandler(inPacket, connection, packetHeader, dataLength);

	//Filter trigger_action messages
	if(packetHeader->messageType == MESSAGE_TYPE_MODULE_TRIGGER_ACTION){
		connPacketModuleAction* packet = (connPacketModuleAction*)packetHeader;

		//Check if our module is meant and we should trigger an action
		if(packet->moduleId == moduleId){
			//It's a ping message
			if(packet->actionType == PingModuleTriggerActionMessages::TRIGGER_PING){

				//Inform the user
				logt("PINGMOD", "Ping request received with data: %d", packet->data[0]);
				
				//TODO: Send PING_RESPONSE
				
			}
		}
	}
}
```
In the `PingModule.h`, you must now also add the definition for this handler or uncomment it.

We can now perform a simple test by flashing this new firmware on our development board again. There is a simple trick that allows us to test the functionality with a single node by pinging the node itself:

![pingmod_2](https://cloud.githubusercontent.com/assets/5893428/9250812/144aad46-41d0-11e5-8847-da2c3429cc81.PNG)

The ConnectionManager will parse the packet and will route it in the packetHandler without broadcasting it. This serves as a kind of localhost command. As you can see, the packet triggered the appropriate action in the node.

#### Step 7
With this working, you should now perform a test with two different nodes. Flash both of them, connect with two terminals and watch how the packet is delivered:

![pingmod_3](https://cloud.githubusercontent.com/assets/5893428/9250953/dd4425f6-41d0-11e5-8725-43ecac54bae4.PNG)

#### Step 8
Now, a proper ping message should, well, .... ping. That's why we need a return packet. Go to `PingModule.h` and add another enum that contains action responses:
```C++
enum PingModuleActionResponseMessages{
	PING_RESPONSE=0
};
```
Then, go back to your .cpp file and insert this updated code:
```C++
void PingModule::ConnectionPacketReceivedEventHandler(connectionPacket* inPacket, Connection* connection, connPacketHeader* packetHeader, u16 dataLength)
{
	//Must call superclass for handling
	Module::ConnectionPacketReceivedEventHandler(inPacket, connection, packetHeader, dataLength);

	//Filter trigger_action messages
	if(packetHeader->messageType == MESSAGE_TYPE_MODULE_TRIGGER_ACTION){
		connPacketModuleAction* packet = (connPacketModuleAction*)packetHeader;

		//Check if our module is meant and we should trigger an action
		if(packet->moduleId == moduleId){
			//It's a ping message
			if(packet->actionType == PingModuleTriggerActionMessages::TRIGGER_PING){

				//Inform the user
				logt("PINGMOD", "Ping request received with data: %d", packet->data[0]);

				//Send PING_RESPONSE
				connPacketModuleAction outPacket;
				outPacket.header.messageType = MESSAGE_TYPE_MODULE_ACTION_RESPONSE;
				outPacket.header.sender = node->persistentConfig.nodeId;
				outPacket.header.receiver = packetHeader->sender;
	
				outPacket.moduleId = moduleId;
				outPacket.actionType = PingModuleActionResponseMessages::PING_RESPONSE;
				outPacket.data[0] = packet->data[0];
				outPacket.data[1] = 111;
	
				cm->SendMessageToReceiver(NULL, (u8*)&outPacket, SIZEOF_CONN_PACKET_MODULE_ACTION + 2, true);

			}
		}
	}

		//Parse Module action_response messages
	if(packetHeader->messageType == MESSAGE_TYPE_MODULE_ACTION_RESPONSE){

		connPacketModuleAction* packet = (connPacketModuleAction*)packetHeader;

		//Check if our module is meant and we should trigger an action
		if(packet->moduleId == moduleId)
		{
			//Somebody reported its connections back
			if(packet->actionType == PingModuleActionResponseMessages::PING_RESPONSE){
				logt("PINGMOD", "Ping came back from %u with data %d, %d", packet->header.sender, packet->data[0], packet->data[1]);
			}
		}
	}
}
```
This code sends a response to the ping request, includes the data that came with the initial request and adds some more data.

#### Step 9
That's it, you should now be able to ping any node in the mesh network and see its response. The intermediate nodes will automatically route all traffic without having to know what kind of message it is.

![pingmod_4](https://cloud.githubusercontent.com/assets/5893428/9251302/cb38c84c-41d2-11e5-95e7-f1bc9faef11c.PNG)

You would probably want to use a counter with the ping message to generate a handle for a ping. Then, you'd be able to calculate the time that it took for the packet to come back through the mesh. And as I've said initially, you would not necessarily want to create new module for pinging other nodes but you'd include this in the StatusReporterModule.

I hope you've been successful by following this tutorial and I'll wait for the modules that you implement on top of Fruitymesh :-)
