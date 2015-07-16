## Spec
Most parts of the protocol should not be modified to enable interoperability. Some of the decisions are found on this page and ongoing discussions will show whether some of these specifications should be changed.

### Manufacturer id
The company id 0x024D is registered with the Bluetooth SIG and may be used by any implementation that conforms to the latest specifications of the FruityMesh protocol. This is detailed here.

### Mesh identifier
The mesh identifier that is currently available to user is 0xF1. No other identifier shall be used. Future versions might change this identifier

### Network identifier
The network identifier can be changed by anyone and will allow different networks to coexist in the same space.

### Node IDs
The node id identifies a device uniquely in one network. Node ids are bound to some regulations:
- 0 is the broadcast address
- 1 - 20 000 is used to address nodes and sinks
- 20 001 - 30 000 is used to address groups
- 30 001 - 31 000 is used to specify the number of hops that a packet can travel. (30 001 e.g. specifies that the packet must only reach the direct neighbours)
- 31 001 - is used when a packet should travel to the shortest sink possible
- 31 002 - ... are reserved
