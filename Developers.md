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
└──   src_examples/       - Code templates and examples
</pre>
Functionality that is not part of the meshing algorithm should be placed in the `fruitymesh/modules/` folder and extend the Module class. A Module will receive all events that it is interested in and can save and load its configuration from flash memory. It can be instantiated multiple times if needed.

Have a look at **[[Class Structure]]** for some more detailed explanations on how the code is structured.

## Configuring FruityMesh
Most settings are found in the `fruitymesh/config/` folder in Config.h. Module specific settings are kept within the Module's header and cpp file.

## Memory Requirements
The memory requirements of the current implementation are not yet optimized much, which is why there is some effort necessary to run it on 16KB RAM chips. If some of the buffers are reduced and the terminal and logging are disabled in the config, FruityMesh will run with 16kb ram devices and the binary will be around 30kb.

The RAM ressource usage is calculated as follows:
- S130 v1.0:
 - 8916 - 10236 bytes depending on the size of the Attribute Table
 - 4 bytes for MBR
 - 1536 bytes for the SoftDevice Callstack

- FruityMesh:
 - .bss + .data sections
 - heap size is dependant on the activated modules and can be queried with Utility::CheckFreeHeap();
 - Callstack is minimal but has not been measured yet

## Want to contribute?
All kinds of contributions are welcome to us. Before you start coding, we'd love to talk to you to make sure that we get along nicely in the development process :smile: 

## About Questions
If you have a general question, the best way is to open a new issue and label it with "question". This way, we can build up a knowledge base of questions and answers that are easily accessible in the future. If it is a commit-specific comment or question, you can just comment under the commit.

## About forking
We'd love to develop the FruityMesh protocol as an interoperable protocol that works across devices from different developers. If you want to make any changes to the protocol itself, please contact us first so that we can work out a mutual agreement. Every implementation that is compatible with the current official release of FruityMesh is welcome to use the M-Way Solutions Company identifier (0x024D) in the manufacturer specific data along with the current mesh identifier. Be sure to read the [[Protocol Specification]] for some basics.

## About contributions
The implementation has been written in C++ because this makes it easy to implement new functionality and seperate it from other parts in a clean way. Refactoring or refinement tips are welcome. If you contribute, please comment your code thorougly and keep the implementation as readable as possible. This will help other contributors to understand the code quickly.
If you have documentation to add, please post a pull request for the wiki repository (https://github.com/mwaylabs/fruitymesh.wiki.git).

#Licence
FruityMesh is published under the GPLv3 version which is available in the repository.