## Spec
Most parts of the protocol should not be modified to enable interoperability. Some of the protocol decisions are found on this page and ongoing discussions will show whether some of these specifications should be changed.

#### Manufacturer id
The company id 0x024D (M-Way Solutions GmbH) is registered with the Bluetooth SIG and may be used by any implementation that conforms to the latest specifications of the FruityMesh protocol. This specification is detailed here.

#### Mesh identifier
The mesh identifier that is currently available to users is 0xF0. No other identifier shall be used. Future versions might change this identifier. The purpose of the mesh identifier is to enable different protocols under the same manufacturer id.

#### Network identifier
The network identifier can be changed by anyone and will allow different networks to coexist in the same space.

#### Node IDs
The node id identifies a device uniquely in one network. Node ids are bound to some regulations:
- 0 is the broadcast address
- 1 - 20 000 is used to address devices (nodes, sinks, ...)
- 20 001 - 30 000 is used to address groups (not yet implemented)
- 30 001 - 31 000 is used to specify the number of hops that a packet can travel. (30 001 e.g. specifies that the packet must only reach the direct neighbours)
- 31 001 - is used when a packet should travel to the shortest sink possible
- 31 002 - ... are reserved

#### JOIN_ME packet
The JOIN_ME packet contains all the information that other nodes can use to determine their best connection partner. There is a version field that must currently be set to 0. Future JOIN_ME packets can have a different version and different values that can then be used in the Cluster Score Function. The current implementation uses the clusterSize and the number of freeIn and freeOut connections.

#### Connection Packets
The mesh uses a number of packets that are sent over connections, these should not be altered to ensure compatibility between nodes.

#### Changing the spec
Well, this is only the start of writing a spec obviously, but there will be more and you can help to shape it. Just come and discuss with us.