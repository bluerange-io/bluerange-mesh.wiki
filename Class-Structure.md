## Main.cpp
This is the entry point of the application. First of all, the SoftDevice, Terminal, Logger, Storage, and other classes are initialized. The event handling routine will take over after everything has been started.

## mesh/Node.cpp
The Node class is responsible for building mesh connections and works hand in hand with the Connection and ConnectionManager classes to accomplish its tasks.

Make sure to have a look at **Node::testDevices** and specify the nRF51 chip ids of your test devices in order to give your nodes some unique ids while testing. This makes it easier to get an overview about what's happening. The chip id is printed to the UART terminal when the node boots up.

## modules/
This folder contains a number of modules that provide specific functionality apart from the meshing protocol. If you want to implement a new Module, you should take the template from the `fruitymesh/src_templates/` folder to get started and have a look at the StatusModule to get an idea of how to implement additional functionality.

If you want to learn more about modules, have at look at this tutorial about [[Implementing a Custom Module]]

## base/
The base folder contains a few classes that are meant as wrappers to the S130 API, these should be made bullet-proof and should be extended to wrap most of the needed functionality to make the code portable.

## nrf/
Some of the nrf specific code is found in this folder. The simple_uart.c has been modified so that the UART input does not block forever if no UART terminal is connected.

## test/
A small testing playground for experimenting with new stuff.

## utility/
Queue, Stack,... better implementations always welcome when tests are provided ;-)