* **SSID** - The name of your wireless network
* **Password** - The password to connect
* **Power saving** - Power saving scheme for WiFi. Default will be good for most devices. If you have a BUS powered device, Minimum or even Maximum may be necessary for stable operation.
* **Power** - Power output of the WiFi. Keep at highest number unless you know what you are doing. This can be tuned to lower power consumption even further or even to improve reception.
* **Auto reboot on connection problem** - Keep this on if you would like the device to automatically reboot if it encounters network problems. This may interfere with data collection for graphs if the network is unavailable. Normally this can be left off.

If you have a BUS powered device (ex. Pow-U), your WiFi settings and other devices on your WiFi may impact power consumption of your device. If the power consumption gets too high, your device may reboot randomly. A good rule for these type of devices is to have a dedicated IoT WiFi with a low amount of traffic and the following configuration:

- 2.4GHz (No problem if combined with 5GHz)
- Roaming disabled (802.11r)

To lower the power consumption further, set DTIM to a number between 3 and 10, higher number means lower power consumption for client. This will impact throughput of your WiFi, so a lower number is better if you have devices on the same network that require some throughput.

Again note that other devices on the network can impact power consumption by keeping WiFi active (Apple TV etc)