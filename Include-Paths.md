Due to a bug in Eclipse, the include paths for C and C++ are rewritten every once in a while to absolute paths. These must both be updated with the following relative paths:

<pre>
"${ProjDirPath}/inc"
"${ProjDirPath}/inc_ustl"
"${ProjDirPath}/inc_c"
"${ProjDirPath}/src"
"${ProjDirPath}/config"
"${WorkspaceDirPath}/../sdk/ehal_latest/include"
"${WorkspaceDirPath}/../sdk/ehal_latest/ARM/CMSIS/CMSIS/Include"
"${WorkspaceDirPath}/../sdk/ehal_latest/ARM/Nordic/nRF51/src"
"${WorkspaceDirPath}/../sdk/ehal_latest/ARM/Nordic/nRF51/CMSIS/include"
"${WorkspaceDirPath}/../sdk/ehal_latest/ARM/Nordic/nRF51/nrf51_sdk/examples/bsp"
"${WorkspaceDirPath}/../sdk/ehal_latest/ARM/Nordic/nRF51/nrf51_sdk/components/ble/ble_services/ble_hids"
"${WorkspaceDirPath}/../sdk/ehal_latest/ARM/Nordic/nRF51/nrf51_sdk/components/ble/ble_radio_notification"
"${WorkspaceDirPath}/../sdk/ehal_latest/ARM/Nordic/nRF51/nrf51_sdk/components/device"
"${WorkspaceDirPath}/../sdk/ehal_latest/ARM/Nordic/nRF51/nrf51_sdk/components/libraries/gpiote"
"${WorkspaceDirPath}/../sdk/ehal_latest/ARM/Nordic/nRF51/nrf51_sdk/components/ble/ble_debug_assert_handler"
"${WorkspaceDirPath}/../sdk/ehal_latest/ARM/Nordic/nRF51/nrf51_sdk/components/drivers_nrf/ble_flash"
"${WorkspaceDirPath}/../sdk/ehal_latest/ARM/Nordic/nRF51/nrf51_sdk/components/ble/ble_error_log"
"${WorkspaceDirPath}/../sdk/ehal_latest/ARM/Nordic/nRF51/nrf51_sdk/components/drivers_nrf/pstorage"
"${WorkspaceDirPath}/../sdk/ehal_latest/ARM/Nordic/nRF51/nrf51_sdk/components/libraries/trace"
"${WorkspaceDirPath}/../sdk/ehal_latest/ARM/Nordic/nRF51/nrf51_sdk/components/softdevice/common/softdevice_handler"
"${WorkspaceDirPath}/../sdk/ehal_latest/ARM/Nordic/nRF51/nrf51_sdk/components/libraries/timer"
"${WorkspaceDirPath}/../sdk/ehal_latest/ARM/Nordic/nRF51/nrf51_sdk/components/softdevice/s130/headers"
"${WorkspaceDirPath}/../sdk/ehal_latest/ARM/Nordic/nRF51/nrf51_sdk/components/drivers_nrf/nrf_soc_nosd"
"${WorkspaceDirPath}/../sdk/ehal_latest/ARM/Nordic/nRF51/nrf51_sdk/components/libraries/bootloader_dfu"
"${WorkspaceDirPath}/../sdk/ehal_latest/ARM/Nordic/nRF51/nrf51_sdk/components/libraries/util"
"${WorkspaceDirPath}/../sdk/ehal_latest/ARM/Nordic/nRF51/nrf51_sdk/components/drivers_nrf/hal"
"${WorkspaceDirPath}/../sdk/ehal_latest/ARM/Nordic/nRF51/nrf51_sdk/components/libraries/scheduler"
"${WorkspaceDirPath}/../sdk/ehal_latest/ARM/Nordic/nRF51/nrf51_sdk/components/ble/common"
"${WorkspaceDirPath}/../sdk/ehal_latest/ARM/Nordic/nRF51/nrf51_sdk/components/ble/device_manager"
"${WorkspaceDirPath}/../sdk/ehal_latest/ARM/Nordic/nRF51/nrf51_sdk/components/libraries/bootloader_dfu/ble_transport"
"${WorkspaceDirPath}/../sdk/ehal_latest/ARM/Nordic/nRF51/nrf51_sdk/components/ble/ble_services/ble_bas"
"${WorkspaceDirPath}/../sdk/ehal_latest/ARM/Nordic/nRF51/nrf51_sdk/components/ble/ble_services/ble_dfu"
"${WorkspaceDirPath}/../sdk/ehal_latest/ARM/Nordic/nRF51/nrf51_sdk/components/ble/ble_services/ble_dis"
"${WorkspaceDirPath}/../sdk/ehal_latest/ARM/Nordic/nRF51/nrf51_sdk/components/ble/ble_services/ble_dis"
</pre>


Under Linker => Library, the following data has to be entered:
### Libraries
CMSIS

### Search Path
"${WorkspaceDirPath}/../sdk/ehal_latest/ARM/Nordic/nRF51/CMSIS/Debug"