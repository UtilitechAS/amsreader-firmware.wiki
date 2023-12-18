AMS reader relies on MQTT to deliver data to Home Assistant. You need to either activate the Home Assistant internal MQTT broker or use a separate broker like Mosquitto. If you don’t already have an MQTT broker connected to your Home Assistant installation, refer to the Home Assistant documentation for more information. Do some testing to verify that it works before proceeding.


## Configuring your AMS reader

Navigate to the configuration page on the AMS reader and locate the MQTT configuration tile. Enter the connection information for your MQTT broker. If authentication is enabled on your broker, insert the username and password. If no authentication is configured, leave these fields blank. Set a client ID that is unique among all the devices connected to your MQTT broker. Then, select “Home Assistant” from the “Payload” dropdown and enter a publish topic where the data should be published. This can NOT be “homeassistant”, but should be something else.

![Screenshot from 2023-12-14 12-33-35](https://github.com/UtilitechAS/amsreader-firmware/assets/4446828/ba470e2e-70ae-4dab-9a3e-67bbac04575a)

Upon selecting “Home Assistant” as the payload, another tile with advanced configuration options will appear. Normally, no changes are needed for these fields. However, if you know what you’re doing, you can modify them.

- **Discovery topic prefix**:  Use this if your Home Assistant listens to a different topic for discovery and status.
- **Hostname for URL**: Use this if you want a different hostname to reach this AMS reader.
- **Name tag**:  Use this if you want to add a name tag to all the sensor names. This is useful if you have multiple AMS readers connected to the same Home Assistant.

After saving the changes (blue button in bottom right corner), the MQTT indicator in the header of the AMS reader GUI should turn green.


## Finding your device in Home Assistant.

After successfully configuring your AMS reader, the device should now be available in Home Assistant under "Devices":

![Screenshot from 2023-12-14 12-57-34-2](https://github.com/UtilitechAS/amsreader-firmware/assets/4446828/f0e9aa92-8478-41b7-a3b8-5c379f63f9bf)

The available sensors will be added as they are discovered by your AMS reader. In some cases, it could take an hour or two before all sensors are available in Home Assistant.

![Screenshot from 2023-12-14 14-35-01](https://github.com/UtilitechAS/amsreader-firmware/assets/4446828/697a6c0e-60f8-415d-8943-40f4aa757f98)


## Configuring the Energy Dashboard in Home Assistant

Once all your sensors have been discovered, you can configure Grid Consumption in your Energy Dashboard in Home Assistant. Navigate to Settings -> Dashboards -> Energy and select “Add consumption” under “Grid consumption”.

![Screenshot from 2023-12-15 10-56-21](https://github.com/UtilitechAS/amsreader-firmware/assets/4446828/ff471d42-4cbd-43b4-b28a-41286d3b84aa)
![Screenshot from 2023-12-15 10-56-34](https://github.com/UtilitechAS/amsreader-firmware/assets/4446828/fa34a3db-c63f-41ec-8190-037377700e43)

Select the “Accumulated active import” sensor as the “Consumed energy” sensor. Then, select “Use an entity with current price” and choose the “Price current hour” as the sensor.

![Screenshot from 2023-12-15 10-56-44](https://github.com/UtilitechAS/amsreader-firmware/assets/4446828/02f9459d-3f06-46e7-9560-2f0c52159335)
![Screenshot from 2023-12-15 10-57-17](https://github.com/UtilitechAS/amsreader-firmware/assets/4446828/35b2b5f3-6564-4b52-a186-e6020512bbc2)

Your Home Assistant installation is now configured to track your consumption. Go to the Energy Dashboard, where you should now see a message saying “There is no data to show”. Wait for the indicated amount of time to let data populate the graph.

![Screenshot from 2023-12-15 12-01-58](https://github.com/UtilitechAS/amsreader-firmware/assets/4446828/c1bf92c5-39f1-45e5-8609-28a073e98df2)

After a while, data should start populating and displaying on your graph:

![Screenshot from 2023-12-17 09-59-51](https://github.com/UtilitechAS/amsreader-firmware/assets/4446828/7a370abb-7c69-41ab-a037-74fe9ba0241a)


### Notes

Please note that some meters (those delivering HAN-NVE payloads) only report accumulated counters once per hour, a few seconds after the hour has ended. This will unfortunately cause the data in the graph to be skewed by one hour.