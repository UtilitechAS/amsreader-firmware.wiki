* **SSID** - The name of your wireless network
* **PSK** - The password to connect
* **Hostname** - Used as to register hostname with DHCP
* **mDNS** - If enabled, the device can be reached from local network via http://hostname.local
* **Static IP** - Optional, if you would like to spcify a static IP for your device

If you have a BUS powered device, your WiFi settings and other devices on your WiFi may impact power consumption of your device. If the power consumption gets too high, your device may reboot randomly. A good rule for these type of devices is to have a dedicated IoT WiFi with the following configuration:

- 2.4GHz
- Roaming disabled

To lower the power consumption further, set DTIM to a number between 3 and 10, higher number means lower power consumption for client. This will impact throughput of your WiFi, so a lower number is better if you have devices on the same network that require some throughput.