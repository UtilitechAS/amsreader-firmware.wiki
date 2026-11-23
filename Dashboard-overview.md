### Header 
![](https://github.com/UtilitechAS/amsreader-firmware/raw/main/images/main-header.png)

In the main header you will find the uptime, temperature, free memory and four indicators: ESP, HAN, WiFi and Services. These will change color depending on the state.

#### ESP
* Green - Voltage is within recommended range (ESP32: 3.1 - 3.5, ESP8266: 2.8 - 3.5)
* Yellow - Voltage is low, but within operating range (ESP32: 3.0 - 3.6, ESP8266: 2.7 - 3.6)
* Red - Voltage is outside operating range
* Will also show voltage if present

#### HAN
* Grey - Device is booting
* Green - Less than 15 sec since last received message
* Yellow - Waiting for the first message after boot, or less than 30 sec since last received message
* Red - More than 30 sec since last received message, or the data could not be read. The reason is shown next to the indicators, for example "Decryption failed and could not be verified, check encryption key"

#### WiFi
* Green - RSSI higher than -75
* Yellow - RSSI higher than -95
* Red - RSSI lower than -95

#### Services
Shows the worst state of all active services: the meter (HAN), MQTT, price service, NTP and cloud connections. Click it to open the status page, where the Services tile lists each service with its state (OK, Connecting, Error or Disabled), details such as meter model, MQTT host, price region or NTP server, and any error message.
* Green - All services OK
* Yellow - At least one service is connecting or waiting
* Red - At least one service reports an error

Date and time. Will only show month, day and timestamp if the timestamp equals your browsers date. Turns red and shows full date if not.

Lastly there are three buttons with icons for:
- Help - Takes you to this wiki
- Info - Shows a status page for your device
- Config - Takes you to the configuration menu


### Sensor displays
![](https://github.com/UtilitechAS/amsreader-firmware/raw/main/images/sensor-displays.png)

Up to four graphical sensor displays which are updated in real time:
- Consumption gauge shows the current wattage imported from the grid and the total accumulated kWh. The maximum limit of this gauge is defined by main fuse and distribution system in [Meter configuration](Meter-configuration)
- Export gauge shows how much you export to the grid. This gauge is only displayed if production capacity is configured in [Meter configuration](Meter-configuration)
- Voltage gauge displays the voltage of all phases (or line voltage in case of IT/TT), within a +/- 10% range.
- Current gauge displays the current of all phases (or line current in case of IT/TT), where maximum is defined by main fuse in [Meter configuration](Meter-configuration)

There is also a text block showing reactive import and export.

### Real time calculation
![](https://github.com/UtilitechAS/amsreader-firmware/raw/main/images/real-time-calculation.png)

A real time update of consumption within the current hour, day and month as well is the highest consumption within an hour in the current month. If you have Thresholds configured in [Threshold configuration](Threshold-configuration) it will also show the threshold. If you have a price region configured and enabled price fetching, it will also show cost. See more about this in [General configuration](General-configuration)

### Future energy price
![](https://github.com/UtilitechAS/amsreader-firmware/raw/main/images/future-energy-price.png)

If you have a price region configured and enabled price fetching, a bar chart with price per kWh for the upcoming hours are displayed. The bars will disappear as each hour are passed and updated with new prices when they become available.

### Energy use last 24 hours
![](https://github.com/UtilitechAS/amsreader-firmware/raw/main/images/dayplot.png)

Consumption within each hour of the last 24 hours. Hour 9 is usage between 9-10 and is calculated when the first accumulated value is received after 10. Latest hour is at the right side of the graph.

Some meters only report accumulated values at the top of the hour. If the software misses one of these, then the next calculation will cover two hours and divide the total value between the two missing hours.

Some meters occasionally repeat the previous hour's accumulated values. From v2.6.0 the device detects this, fills in that hour itself (from its own measurements, or by dividing the next value between the two hours) and does not publish the repeated counters over MQTT.

### Energy use last month
![](https://github.com/UtilitechAS/amsreader-firmware/raw/main/images/monthplot.png)

Consumption within each day of the last month. Day 5 is usage from 00:00 to 23:59 that day and is calculated when the first accumulated value is received after midnight. Latest day is at the right side of the graph.

Same as for daily graph, if a midnight value is missed, the next calculation will cover two days and be equally divided between the two.

### Temperature sensors
![](https://github.com/UtilitechAS/amsreader-firmware/raw/main/images/tempsensors.png)

If you have more than one [temperature sensor](Temperature-sensors), a bar chart with a bar for each sensor is shown. A configuration link opens a page where the user can configure name for each sensor as well as select which ones will be included in the average temperature shown in the status bar.