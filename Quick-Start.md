## Quick start
![eclipse-luna](https://cloud.githubusercontent.com/assets/5893428/9410926/5f569c88-4823-11e5-92b9-40f4cb8e15ea.png)
![cplusplus](https://cloud.githubusercontent.com/assets/5893428/9410969/8e6caff8-4823-11e5-8256-6c4f2fccf0fa.png)

FruityMesh was built with Eclipse and GCC and is mainly written in C++, with some small C++11 bits. Setting up the development environment is a little tedious but worth the effort once it's done. If you have installation improvements, contact us and we'll update this guide accordingly.

You have two possibilities:
- **[Flashing the precompiled firmware](#flashing-the-precompiled-firmware)** will take you about **5 minutes**.
- If you want to compile it yourself you need to **[Setup Eclipse and compile FruityMesh yourself](#setup-eclipse-and-compile-fruitymesh-yourself)**. This will take you some more time until everything is ready to go.

# Flashing the precompiled firmware

#### 1. Download the latest Release of the S130 SoftDevice
The SoftDevice enables the application to use Bluetooth Low Energy and is available from here (download the latest 2.0.0 version of the S130-SD):
> <https://www.nordicsemi.com/eng/Products/Bluetooth-Smart-Bluetooth-low-energy/nRF51822#Downloads>

#### 2. Download
##### Windows
###### 1. Download nRFgo Studio
nRFgo Studio is a tool that lists all of your development devices and lets you flash a Bluetooth Low Energy software stack and an application. Get it here:
> <https://www.nordicsemi.com/chi/node_176/2.4GHz-RF/nRFgo-Studio#Downloads>

###### 2. Flash the SoftDevice and the Application
In nRFgo Studio, select your development board, program the s130_nrf51_####_softdevice.hex and afterwards program the latest version of the FruityMesh Application from the `fruitymesh/binary/` folder.

![nrfgostudio](https://cloud.githubusercontent.com/assets/5893428/9220719/d0517264-40e4-11e5-8af5-edac1dc5bd8a.png)

##### OSX & Linux
###### 1. Download JLink Commander
You can flash the device using the JLink Commander utility that you can download directly [here](https://www.segger.com/j-link-software.html) or using your system's package manager.

###### 2. Fix the SoftDevice and FruityMesh Paths
Before you can flash the Softdevice and FruityMesh, you should adjust following necessary path names in the fruitymesh deploy folder to your downloaded softdevice hex binary and the FruityMesh hex binary.

Line 2 in `deploy/upload_softdevice.jlink` to:
```bash
loadbin "/path/to/unzipped/softdevice.hex" 0
```

Line 4 in `deploy/upload_fruitymesh.jlink` to:
```bash
loadfile /path/to/your/cloned/fruitymesh/binary/FruityMesh_0.1.7_app_only.hex
```

###### 3. Flash the SoftDevice and FruityMesh to the Nordic Dongles
Plug in the Nordic Dongles and execute the following commands from the fruitymesh home folder:
```bash
jlinkexe deploy/upload_softdevice.jlink
jlinkexe deploy/upload_fruitymesh.jlink
```

#### 3. Get started
You're now ready to test FruityMesh. Continue [here](#get-started).

# Setup Eclipse and compile FruityMesh yourself

### Windows
For a quick installation of the Build Environment under Windows, it is the best to use this repository that contains detailed installation instructions:

https://github.com/mwaylabs/fruitymesh-devenv

Once you've compiled FruityMesh, you should flash it on a nRF51 DK or Dongle. There is a deploy script (windows batch) in `fruitymesh/deploy/` that can be used to flash multiple devices in parallel by using the nrfjprog utility. It expects a parameter (Debug or Release) that determines which version is flashed.

### OSX / Linux
Mac OS X users have multiple options. Running the build environment in a virtual machine, or using an ansible script to install the development environment locally. Have a look at these two projects:

Devsetup in a virtual machine: https://github.com/ihassin/fruity-ubuntu-vm

Local OSX Dev. Setup: https://github.com/ihassin/fruitymesh-mac-osx

### More
With the release of the nRF51 8.x SDK, Nordic [introduced GCC compatibility and included linker files](https://devzone.nordicsemi.com/tutorials/7/development-with-gcc-and-eclipse/), these have not yet been tested. Compiling FruityMesh with Keil should also be possible. If anyone has a good tutorial for setting up these environments, he's welcome to share.




# Get started
1. Next, open a Terminal (I recommend [Putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) for Windows, the pre-installed screen on OSX) and connect via UART with the following settings:
  - **Connection Type:** Serial
  - **Speed:** 38400
  - **Data bits:** 8
  - **Stop Bits:** 1
  - **Parity:** None
  - **Flow control:** RTS/CTS (Hardware)

> Note to OSX users: To find out which serial port to open, you can list all devices under /dev/cu.* and pick the one that says usbmodem.

2. After you reset the devices, the Terminal should provide you with a prompt:
![Terminal](https://cloud.githubusercontent.com/assets/5893428/8719642/81fd728a-2bad-11e5-93d6-6143ee00075d.png)

3. You may now enter a number of commands to trigger actions. Here are some important ones:
  - **status:** will show you the status of the node and its connections
  - **reset:** performs a system reset
  - **data:** sends data through the mesh that other nodes will output to the terminal
  - **bufferstat:** Lists buffered JOIN_ME packets
  - **debug all:** Enables/Disables all debug messages with their debug tags
  - **debug *[tag]*:** Toggles filtering for any debug tag

4. Next, connect and flash another node to the network and you should observe that they connect to each other after a short amount of time. You'll see that the LED will switch from red to a single blue flash.

5. If you enter the command **leds on**, the other node should switch its led to white. When you enter **leds off**, it will go back to connection signaling mode.

6. Now, connect with another Terminal to the second Node and enter **data** in the command prompt and observe how the data is sent to the other node and outputted on the other terminal.

7. You can add as many nodes as you like to the network and see how it reacts. If you remove a node, the network will try to repair this connection.

# What's next
Take a look at the [[Features]] page for a detailed overview of the possibilities and check out [[Usage]] for usage instructions. If you're ready to contribute to the development of FruityMesh, see [[Developers]] for a roadmap and for instructions on how to take part.

If you want to start programming with FruityMesh, you should definitely have a look at the [[Tutorials]] page for some guided introduction.