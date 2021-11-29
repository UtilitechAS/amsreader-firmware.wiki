In the [Release section](https://github.com/gskjold/AmsToMqttBridge/releases) of this repository, you will find precompiled binaries for ESP8266 and ESP32 boards.



Use [esptool.py](https://github.com/espressif/esptool) for flashing. The procedure differs for ESP8266 and ESP32. Substitute the command with appropriate COM port.

***ESP8266***

Linux:
```esptool.py --port /dev/ttyUSB0 write_flash 0x0 firmware.bin```

Windows:
```esptool.py --port COM1 write_flash 0x0 firmware.bin```


***ESP32***

For ESP32 you will need three files to flash the device, firmware.bin and partitions.bin you get from the [Release section](https://github.com/gskjold/AmsToMqttBridge/releases) of this repository. The third file is the bootloader file that you can get from [Arduino ESP32 bootloader](https://github.com/espressif/arduino-esp32/tree/master/tools/sdk/esp32/bin). The default bootloader is [bootloader_dio_40m.bin](https://github.com/espressif/arduino-esp32/raw/master/tools/sdk/esp32/bin/bootloader_dio_40m.bin)

Linux
```esptool.py --chip esp32 --port /dev/ttyUSB0 --baud 460800 --before default_reset --after hard_reset write_flash -z --flash_mode dio --flash_freq 40m --flash_size detect 0x1000 bootloader.bin 0x8000 partitions.bin 0x10000 firmware.bin```

Windows
```esptool.py --chip esp32 --port COM1 --baud 460800 --before default_reset --after hard_reset write_flash -z --flash_mode dio --flash_freq 40m --flash_size detect 0x1000 bootloader.bin 0x8000 partitions.bin 0x10000 firmware.bin```
