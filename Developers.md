## Want to contribute?
All kinds of contributions are welcome to us. Before you start coding, we'd love to talk to you to make sure that we get along nicely in the development process :smile: 

## About forking
We'd love to develop the FruityMesh protocol as an interoperable protocol that works across devices from different developers. If you want to make any changes to the protocol itself, please contact us first so that we can work out a mutual agreement. Every implementation that is compatible with the current official release of FruityMesh is welcome to use the M-Way Solutions Company identifier (0x024D) in the manufacturer specific data along with the current mesh identifier.

## Feature Roadmap
- Implement mesh-wide encryption by leveraging BLE connection encryption
- Implement generic filtering in ScanningModule to filter and group packets based on different conditions
- Implement DFU functionality over the mesh
- Enhance the AdvertisingModule to allow different advertising messages that are rotated
- Extend the StatusReporterModule to include more information
- Implement message splitting
- Implement timestamp synchronization
- Implement configurable sleep times

#### File structure
<pre>
.
├──  config/           - configuration header files
├──  deploy/           - batch files to simplify deployment
├──  inc/              - main include directory for C++ headers
├──  inc_c/            - include directory for C headers
├──  linker/           - linker scripts for the S130 SoftDevice
├──  src/ 
├──  ├──  base/        - Wrappers for SoftDevice functions
├──  ├──  mesh/        - Mesh functionality
├──  ├──  modules/     - Additional functionality
├──  ├──  nrf/         - Necessary C files/libraries for the nRF51
├──  ├──  utility/     - Helper Classes  
├──  └──  Main.cpp     -  Startup Code
└──   templates/       - Code templates
</pre>
Functionality that should not be part of the meshing algorithm should be placed in the module/ folder and extend the Module class. A Module will receive all events that it is interested in and can save and load its configuration from flash memory.

## Configuring FruityMesh
Most settings are found in the config folder in Config.h. Module specific settings are kept within the Module's header and cpp file.

## Memory Requirements
The memory requirements of the current implementation are not yet optimized much, which is why there is some effort necessary to run it on 16KB RAM chips. If some of the buffers are reducted with terminal and logging disabled in the config, FruityMesh will run with 16kb ram devices and the binary will be around 30kb.

The RAM ressource usage is calculated as follows:
S130 v1.0:
- 8916 - 10236 bytes depending on the size of the Attribute Table
- 4 bytes for MBR
- 1536 bytes for the SoftDevice Callstack

FruityMesh:
- .bss + .data sections
- heap size is dependant on the activated modules and can be queried with Utility::CheckFreeHeap();
- Callstack is minimal but has not been measured yet

#Licence
FruityMesh is published under the GPLv3 version which is available in the repository.