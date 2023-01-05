GPIO pin for M-Bus is configured in the GPIO setup page. The rest of the configuration in done in the meter configuration page.

* **Baud rate**, **Parity** and **inverted** - Configuration to communicate with meter. Please see [Known hardware configurations](Known-hardware-configurations)
* **Voltage** - You most likely have a 400V system even though you have 230V in your sockets. Your meter should be marked with either 230V or 230V/400V (which means 400V). Together with main fuse size, this is used to calculate the max limit for the graph.
* **Main fuse** - Size of your main fuse. Together with distribution system, this is used to calculate the max limit for the graph.
* **Production capacity** - If you have solar power or other plant at home, add your peak kW capacity for the production graph.
* **Encryption key** and **Authentication key** - If your meter uses encryption.
* **Multipliers** - If any of the values presented in user interface or via MQTT is off by a factor, change this setting to correct the values.