To find out which firmware your device should get, the device sends some information about itself to the firmware server at hub.amsleser.no. The information is also kept for statistical purposes.

The device asks the server for the next available version in the selected [firmware channel](Firmware-Channels) about 20 seconds after boot and then once a day (`/hub/firmware/<chip>/<channel>/next`). When an upgrade starts, it asks for the details of the version to install (`.../<version>/details`) and then downloads the firmware in parts (`.../<version>/chunk`). The firmware updater is part of this firmware; the relevant code is in [AmsFirmwareUpdater.cpp](https://github.com/UtilitechAS/amsreader-firmware/blob/main/src/AmsFirmwareUpdater.cpp).

The following headers are attached to these requests:

| Header | Sent with | Description | Purpose |
|---|---|---|---|
| x-AMS-version | next, details, chunk | Current version of your firmware | Used to determine next safe version |
| x-AMS-STA-MAC | next, details | MAC address of WiFi modem | Used to identify the device |
| x-AMS-AP-MAC | next, details | Access point MAC address | |
| x-AMS-chip-size | next, details | Total size of flash | Used to determine if new firmware will fit |
| x-AMS-board-type | next, details | Board type | |
| x-AMS-meter-mfg | next, details | Meter manufacturer, when known | |
| x-AMS-meter-model | next, details | Meter model, when known | |
| x-AMS-free-space | details | Free space on flash | Used to determine if new firmware will fit |
| x-AMS-sketch-size | details | Size of the current firmware | Used to determine if new firmware will fit |
| x-AMS-sketch-md5 | details | MD5 checksum of current firmware | Used to determine if current firmware is intact |
| x-AMS-sdk-version | details | ESP SDK version of current firmware | |
| x-AMS-mode | details | What mode was used to upgrade | |

All values above are kept to build statistics about firmware upgrades. Note that IP address is not linked to this information. 

IP address will only exist in server access logs for up to one month.
