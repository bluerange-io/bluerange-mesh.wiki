## Introduction
Using a mesh atop of Bluetooth Low Energy does only make sense when it can operate on low Energy. Simple, isn't it? Well, not too simple. There are tons of settings that affect the performance of FruityMesh and some use-cases will require different setting for some of these parameters. Many of these settings have been benchmarked with the current implementation. Measurements were done with the nRF51 DK with chip version QFACA1. The system consumption for many of these cases are detailed in this document.

### Sleeping
Doing nothing will still cost some energy because the RAM and the Low Frequency clock must be running at all times. This costs about 5.6µA at all times. But because the mesh implementation needs some timers, different values have been tested:
- Every 1000ms: 6.3µA
- Every 500ms: 7µA (Seems like a good balance between power and functionality)
- Every 100ms: 11.5µA

The Sleep Power mode should be set to NRF_POWER_MODE_LOWPWR which seems to be the default because constant latency will consume 1mA on average.

The DC/DC converter should be enabled to save 10-20% during radio activity. According to Nordic, this is only the case with the latest chip revision 3.

Because the 500ms seemed like a sensible choice, all further measurements have been made with 500ms timer enabled.

### Advertising
Different Advertising intervals will result in a very different power consumption. These values have been measured with DC/DC on and advertising on all three channels:
- Advertising every 25ms will consume 770µA
- Advertising every 100ms will reduce the system consumption to 222µA

This does mostly scale linearly.

### Scanning
There's nothing like scanning when it comes to draining the battery as quickly as possible, even with DC/DC on:
- Scanning at 50% duty cycle: 5.4mA
- Scanning at 100% duty cycle: 10.8mA

### Connections
Next up, we tested the BLE connections with the DC/DC on, both as a Master and as a Slave:
- 1 Connection with an interval of 100ms: 77µA (empty PDUs), 134µA (20byte each connection event)
- 2 Connections with 100ms each: 142µA (empty PDUs)
- 3 Connections: 211µA

The differences between a Slave and a Master connection were not directly measurable because of the good sleep clocks but the Slave will probably use a bit more energy because it has to synchronize on the Master at each connection event.

A connection at 30ms used 230µA with empty data packets and 270µA with 20 byte payloads. This suggests that each connection adds a rather constant amount of energy consumption and having three connections at 100ms instead of only one will consume a little less than three times the amount of a single connections.

### Mesh Discovery
Measuring mesh discovery consumption is a little tricky because of the SoftDevice scheduling. Sometimes discovery will use less energy while the device has a connection in contrast to a device without connections because the different tasks (scanning/advertising/connection events/...) will collide.

Ultra High Discovery with:
- 100ms advertising on all channels
- 40ms scan interval
- 20ms scan window
- 3s in DISCOVERY state
- 1s + 1 random second in BACK_OFF state
- => 2.2mA with one connection and 2.6 mA without a connection

Medium Discovery with:
- 200ms advertising on all channels
- 1000ms scan interval
- 20ms scan window
- 3s in DISCOVERY state
- 1s + 1 random second in BACK_OFF state
- => 240µA with one connection and 200µA without a connection

Low Discovery with:
- 1000ms advertising on all channels
- 2000ms scan interval
- 10ms scan window
- 8s in DISCOVERY state
- 5s + 5 random second in BACK_OFF state
- => 110µA with one connection and 60µA without a connection

### What does that mean?
In general, discovery should be switched off after all devices have joined the network. Once a device loses a connection, discovery should be switched on again. This is not yet fully implemented, but the device that lost the connection will switch back to discovery.
Many use-cases will require advertising to be switched on permanently. Depending on the intervals, devices are recognized sooner or later.

Under good conditions, connections should not break up often. While everything is connected, every node will need about 150-250µA at a connection interval of 100ms. If you do not need a connection this fast, you can easily set the connection interval to a very low 4000ms. This should give you a power consumption as low as 20µA.

### How to help?
It is still unclear which intervals provide a good performance/energy balance, help us to find the best settings. The slave connection procedure still has problems with high intervals as of now.

The currents of the development board can be measured according to the nRF51-DK Guide and this tutorial:
[https://devzone.nordicsemi.com/tutorials/11/nrf51-current-consumption-guide/](https://devzone.nordicsemi.com/tutorials/11/nrf51-current-consumption-guide/)