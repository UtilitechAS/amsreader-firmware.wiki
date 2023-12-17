AMS reader is dependent on MQTT to deliver data to MQTT. Either you need to activate the internal MQTT broker, or have a separate broker like Mosquitto. If you don't already have a MQTT broker connected with you Home Assistant installation, see Home Assistant documentation for more information.


## Configure your AMS reader

On the AMS reader, go to the configuration page and find the MQTT configuration tile. Insert the connection information to your MQTT broker. If authantication is enabled on your broker, add the username and password. If no authentication is configured, leave these fields blank. Set a client ID, this needs to be unique among all the devices you have connected to your MQTT broker. Then select "Home Assistant" from the "Payload" dropdown and enter a publish topic where the data should be published. This can NOT be "homeassistant", but should be something else.

![Screenshot from 2023-12-14 12-33-35](https://github.com/UtilitechAS/amsreader-firmware/assets/4446828/ba470e2e-70ae-4dab-9a3e-67bbac04575a)

When you have selected "Home Assistant" as payload, another tile with advanced configuration appears. Normally no change is needed for these fields. If you know what you are doing, you can change them.

**Discovery topic prefix** - In case your Home Assistant is listening to a different topic for discovery and status.
**Hostname for URL** - In case you want a different hostname to reach this AMS reader.
**Name tag** - In case you want to add a name tag on all the sensor names. This is useful if you have multiple AMS readers connceted to the same Home Assistant.

After the details have been saved, you should see the MQTT indicator in the header of the AMS reader GUI go green.


## Find your device in Home Assistant.

After successfully configuring your AMS reader, the device should now be available in Home Assistant under "Devices":

![Screenshot from 2023-12-14 12-57-34-2](https://github.com/UtilitechAS/amsreader-firmware/assets/4446828/f0e9aa92-8478-41b7-a3b8-5c379f63f9bf)

The available sensors will be added as they are discovered by your AMS reader. In some cases it could take an hour or two before all sensors are available to you in Home Assistant.

![Screenshot from 2023-12-14 14-35-01](https://github.com/UtilitechAS/amsreader-firmware/assets/4446828/697a6c0e-60f8-415d-8943-40f4aa757f98)


## Configure Energy Dashboard in Home Assistant

Once all your sensors have been discovered, you can go to you Energy Dashboard in Home Assistant and configure Grid Consumption. Go to Settings -> Dashboards -> Energy and select "Add consumption" under "Grid consumption". 

![Screenshot from 2023-12-15 10-56-21](https://github.com/UtilitechAS/amsreader-firmware/assets/4446828/ff471d42-4cbd-43b4-b28a-41286d3b84aa)
![Screenshot from 2023-12-15 10-56-34](https://github.com/UtilitechAS/amsreader-firmware/assets/4446828/fa34a3db-c63f-41ec-8190-037377700e43)


Select the "Accumulated active import" sensor as the "Consumed energy" sensor and then select "Use an entity with current price" and select the "Price current hour" as the sensor.

![Screenshot from 2023-12-15 10-56-44](https://github.com/UtilitechAS/amsreader-firmware/assets/4446828/02f9459d-3f06-46e7-9560-2f0c52159335)
![Screenshot from 2023-12-15 10-57-17](https://github.com/UtilitechAS/amsreader-firmware/assets/4446828/35b2b5f3-6564-4b52-a186-e6020512bbc2)

Your Home Assistant installation is now configured to track your consumption. Go to the Energy Dashboard, where you should now see a message saying "There is no data to show". Wait the indicated amount of time to let data populate the graph.

![Screenshot from 2023-12-15 12-01-58](https://github.com/UtilitechAS/amsreader-firmware/assets/4446828/c1bf92c5-39f1-45e5-8609-28a073e98df2)

After a while, data should populate and display in your graph:

![Screenshot from 2023-12-17 09-59-51](https://github.com/UtilitechAS/amsreader-firmware/assets/4446828/7a370abb-7c69-41ab-a037-74fe9ba0241a)


### Notes

Please note that some meters only report accumulated counters once per hour, a few seconds after the hour has ended. This will cause the data in the graph to be skewed one hour unfortunately...