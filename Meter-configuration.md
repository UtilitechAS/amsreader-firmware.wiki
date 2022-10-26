GPIO pin for M-Bus is configured in the GPIO setup page. The rest of the configuration in done in the meter configuration page.

* **Manufacturer**, **Model** and **ID** - Read only parameters that will automatically populate if reported by your meter
* **Baud rate** and **Parity** - Configuration to communicate with meter. Please see [Known hardware configurations](Known-hardware-configurations)
* **Distribution system** - Choose 230V or 400V system. Together with main fuse size, this is used to calculate the max limit for the graph.
* **Main fuse** - Size of your main fuse. Together with distribution system, this is used to calculate the max limit for the graph.
* **Production capacity** - If you have solar power or other plant at home, add your peak kW capacity for the production graph.
* **Encryption key** and **Authentication key** - If your meter uses encryption, add the details here.