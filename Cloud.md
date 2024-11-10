Various possibilities to send data to a cloud service

## AMS reader cloud
Send the data from your meter to our server, making them available when you are not home, through [our cloud service](https://www.amsleser.cloud/). 

To use this service, register your personal account at [https://www.amsleser.cloud/](https://www.amsleser.cloud/). Then go to the configuration page of your device and click "Connect device to my cloud account". The device will then be attached to your personal account in our cloud service.

Configuration:
* **Protocol** - What protocol should be used for update
  * UDP - Stateless connection which has very low memory footprint and is generally faster. Currently NOT recommended because of stability issues
  * TCP - Stateful connection, still pretty fast and ensures reliable delivery. We recommend this protocol
  * HTTP - Delivers via HTTP protocol. Use this if you are behind a restrictive firewall

## Energy Speedometer
If you have a [EnergySpeedometer](https://www.energyspeedometer.com/) you can tick this to send data to them. A QR code to scan in the app will appear. Please consult [EnergySpeedometer](https://www.energyspeedometer.com/) for any issues regarding this connection.