### Prerequisites
- [Eclipse CDT](http://www.eclipse.org/downloads/packages/eclipse-ide-cc-developers/marsr)
- [GCC ARM embedded](https://launchpad.net/gcc-arm-embedded)
- [GNU ARM Eclipse Build Tools](http://gnuarmeclipse.livius.net/blog/build-tools-windows/)
- [Nordic nRF51 SDK 9.0](https://developer.nordicsemi.com/nRF51_SDK/nRF51_SDK_v9.x.x/)

The best way to get everything running is by following this tutorial:

[http://embeddedsoftdev.blogspot.de/p/eclipse.html](http://embeddedsoftdev.blogspot.de/p/eclipse.html)

The folder structure that was used internally has been set up by using junctions to keep everything cleanly seperated.
<pre>
.
├──  nrf/ 
├──  ├──  projects/
├──  ├──    └──fruitymesh/       - This git repository
├──  ├──  sdk/                      
├──  ├──  ├──  arm_cmsis/                     
├──  ├──  ├──  ehal_latest/                  
├──  ├──  ├──  gcc_arm_embedded/               
├──  ├──  ├──  gnu_arm_eclipse_build_tools/    
├──  ├──  └──  nrf_sdk_latest/             
└──  └──  workspace/       - Eclipse workspace
</pre>

After everything is set up, you can open the project in Eclipse.


Eclipse has some bugs concerning relative paths and appears to convert them to absolute paths from time to time, which is why you should probably replace them under C/C++ Build => Settings => [Both C and C++] => Includes => Include paths. You can find the list [here](Include Paths).

The linker file is set to an absolute path, if anyone knows how to properly configure a relative path, they're welcome :-)