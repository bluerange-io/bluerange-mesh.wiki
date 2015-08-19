### Where to ask questions?
Just open a new issue and tag it with the label "question". You can find all user questions on this page:

**[FruityMesh Questions](https://github.com/mwaylabs/fruitymesh/issues?q=label%3Aquestion)**

### Can I use FruityMesh with chipset XXXX?
The answer is: Probably not. FruityMesh has been developed on the Nordic nRF51 Series. This includes both the nRF51422 and 511822. It needs the S130 SoftDevice (Supported on IC revision >= 3) which provides a Bluetooth Low Energy stack that supports concurrent operations as Peripheral/Central/Advertiser and Observer. Connection and disconnection are managed by the FruityMesh algorithm but having concurrent operations is the key to this technology because it consumes less power than advertising and scanning.
The nRF52 series, however, is the successor to the nRF51 chip and will probably be supported in the future. Other BLE stacks might also catch up and implement concurrent operations.

### How is this different from a broadcast mesh?
FruityMesh is based on BLE connections instead of broadcasting and advertising. Some of the advantages of this approach are:
- There are 37 connection channels and only 3 advertising channels which means that packets are delivered with less effort and with less collisions
- In contrast to a broadcasting mesh, connections can be active at all times while still using less energy than advertising and scanning at times