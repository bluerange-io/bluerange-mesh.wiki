## Features
- Automeshing with [[the FruityMesh algorithm]]
- UART Terminal to execute commands with a list of arguments (see [[Usage]])
- Debug Logger with support for filtering log tags (see [[Usage]])
- Buffered Packets, either reliable or unreliable (WRITE_CMD, WRITE_REQ)
- Modular structure with persistent module configurations (see [[Modules]])
- [[AdvertisingModule|Modules]] for custom broadcast messages
- [[StatusReporterModule|Modules]] for monitoring the nodes
- [[ScanReporterModule|Modules]] to filter incoming messages
- Time Synchronisation over the mesh (see [[Usage]])
- Encrypted mesh connections (experimental)

## Feature Roadmap
- Implement mesh-wide encryption by leveraging BLE connection encryption
- Implement generic filtering in ScanningModule to filter and group packets based on different conditions
- Implement DFU functionality over the mesh
- Enhance the AdvertisingModule to allow different advertising messages that are rotated
- Extend the StatusReporterModule to include more information
- Implement configurable sleep times

## Battery Consumption
Take a look at [[Battery Consumption]] in order to get an idea of the achievable battery runtimes with Fruitymesh.