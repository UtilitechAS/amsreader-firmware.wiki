Various possibilities to send data to a cloud service

## AMS reader cloud
Send the data from your meter to our server, making them available when you are not home, through [our cloud service](https://www.amsleser.cloud/). 

To use this service, register your personal account at [https://www.amsleser.cloud/](https://www.amsleser.cloud/). Then go to the configuration page of your device and click "Connect device to my cloud account". The device will then be attached to your personal account in our cloud service.

Configuration:
* **Protocol** - What protocol should be used for update
  * UDP - Stateless connection which has very low memory footprint and is generally faster. Currently NOT recommended because of stability issues
  * TCP - Stateful connection, still pretty fast and ensures reliable delivery. We recommend this protocol
  * HTTP - Delivers via HTTP protocol. Use this if you are behind a restrictive firewall

## Flexpartner.Energy
Previously called Energy Speedometer. Available on ESP32 based readers. Tick this to send data to Flexpartner.Energy. The device's MAC address and meter ID are shown together with a QR code to scan in their app. The meter ID is read from the meter, so the QR code only appears once the device has received data from the meter. Please consult Flexpartner.Energy for any issues regarding this connection.