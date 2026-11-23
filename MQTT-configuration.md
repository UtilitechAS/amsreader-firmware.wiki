This firmware is using [256dpi/arduino-mqtt ](https://github.com/256dpi/arduino-mqtt) which is currently implementing MQTT 3.1.1. 

### Configuration options

* **SSL** - Tick this if your MQTT server is secured by SSL. Buttons to upload CA, Certificate and Private key will appear
* **Server** - Hostname or IP for MQTT server. If you are using MQTT SSL, this needs to be the hostname reported by the SSL certificate
* **Port** - Port for MQTT, normally 1883 for plain and 8883 for SSL
* **Username** - If authentication is enabled on your MQTT server
* **Password** - If authentication is enabled on your MQTT server
* **Client ID** - A alphanumeric identitifier for your device. This needs to be unique between all clients connect to the MQTT server
* **Payload** - How to output the data, valid choices are:
  * [Raw (full)](#topics-in-raw-mode) - Raw values sent to separate topics, see list of all topic further down
  * [Raw (minimal)](#topics-in-raw-mode) - Same as full, but only send value if it has changed
  * [Domoticz](#domoticz) - Specialized format used by Domoticz home automation, additional configuration is required
  * [Home Assistant](#home-assistant) - Uses custom defined JSON data, but also sends information about sensors to HA for autodiscovery
  * [JSON (classic)](#json-mode) - A JSON containing all data from the meter
  * [JSON (multi topic)](#json-mode) - Same as classic, but where the different payloads are sent to separate topics
  * [JSON (flat)](#json-mode) - Same as classic, but where all the values exists on a single JSON level
  * [HEX dump](#hex-dump) - Dumps the raw HEX formatted data as received from the meter
* **Publish topic** - The topic we will publish data to
  * Required field, no data will be sent if this is blank
  * If Raw payload is used, this is the root topic for all values
  * In case of Home Assistant payload, this still needs to be set, but DO NOT use "homeassistant" as value
  * If you have multiple AMS readers sending to the same MQTT broker, the publish topic should be unique
* **Subscribe topic** - A topic to listen for [commands](https://github.com/UtilitechAS/amsreader-firmware/wiki/MQTT-configuration#commands-that-can-be-sent-to-the-subscribe-topic)
  * Will be <publishtopic>/command if nothing is configured
* **Update method** - How often we should send data to MQTT
  * Real time - Send all data in real time
  * Interval - Only send data at given interval
* **Interval** - If sending data at an interval, this configures the delay between the updates
* **Timeout** - Controls the default timeout for all commands in milliseconds (default: 1000)
* **Keep-alive** - Controls the keep alive interval in seconds (default: 60)
* **Auto-reboot** - Reboot if connection is lost more than this amount of minutes (default: 0, disabled)
* **Allow destructive commands** - Allow the reboot and factoryreset [commands](#commands-that-can-be-sent-to-the-subscribe-topic) over MQTT (default: off)

All SSL files should be uploaded in DER format, usually .pem or .crt file extension. All the files need to be uploaded for SSL to work.

* **CA** - The CA that your certificate and private key was signed with
* **Certificate** - The client certificate file
* **Private key** - The client private key file

**WARNING** ESP8266 may not have enough memory to perform MQTT with SSL. If you configure SSL and it does not work, a emergency factory reset will be necessary (or re-flash)



### JSON mode
Sends all data on single topic in classic mode, or separate topics in multi topic mode. Depending on your meters data output, you can receive one or more of the following:
* [List 1](https://github.com/UtilitechAS/amsreader-firmware/wiki/Message-formats#list-1) - Usually every 2.5s (Norway)
* [List 2](https://github.com/UtilitechAS/amsreader-firmware/wiki/Message-formats#list-2) - Usually every 10s (Norway)
* [List 3](https://github.com/UtilitechAS/amsreader-firmware/wiki/Message-formats#list-3) - Usually every hour (Norway)
* [List 4](https://github.com/UtilitechAS/amsreader-firmware/wiki/Message-formats#list-4) - Most likely every 10s (Denmark)
* [System](https://github.com/UtilitechAS/amsreader-firmware/wiki/Message-formats#system-data) - Every 60s
* [Prices](https://github.com/UtilitechAS/amsreader-firmware/wiki/Message-formats#prices) - Every time the active price point changes, at boot and when new prices have been fetched. That is every hour at 60 minute price resolution, every 15 minutes at 15 minute resolution. Requires price fetching or a fixed price in [Price configuration](Price-configuration)
* [Firmware upgrade](https://github.com/UtilitechAS/amsreader-firmware/wiki/Message-formats#firmware-upgrade) - Every 60s

For all payload formats, the device also publishes:
* [Services](https://github.com/UtilitechAS/amsreader-firmware/wiki/Message-formats#services) - {publish topic}/services, when a service changes state and at least every 60s (retain flag)
* [Events](https://github.com/UtilitechAS/amsreader-firmware/wiki/Message-formats#events) - {publish topic}/event, when something happens, for example the meter stops sending data (no retain flag)

### Topics in raw mode
* {publish topic}/id - MAC address (retain flag)
* {publish topic}/uptime - Device uptime in seconds
* {publish topic}/vcc - ESP Vcc in volts
* {publish topic}/rssi - ESP WiFi RSSI
* {publish topic}/temperature - Average temperature
* {publish topic}/temperature/{address} - If you have multiple digital temperature sensors
* {publish topic}/meter/id (retain flag)
* {publish topic}/meter/type (retain flag)
* {publish topic}/meter/clock
* {publish topic}/meter/powerfactor
* {publish topic}/meter/import/reactive/accumulated (retain flag)
* {publish topic}/meter/import/active/accumulated (retain flag)
* {publish topic}/meter/export/reactive/accumulated (retain flag)
* {publish topic}/meter/export/active/accumulated (retain flag)
* {publish topic}/meter/import/active/accumulated/tariff1 (retain flag)
* {publish topic}/meter/import/active/accumulated/tariff2 (retain flag)
* {publish topic}/meter/export/active/accumulated/tariff1 (retain flag)
* {publish topic}/meter/export/active/accumulated/tariff2 (retain flag)
* {publish topic}/meter/l1/current
* {publish topic}/meter/l1/voltage
* {publish topic}/meter/l1/powerfactor
* {publish topic}/meter/l2/current
* {publish topic}/meter/l2/voltage
* {publish topic}/meter/l2/powerfactor
* {publish topic}/meter/l3/current
* {publish topic}/meter/l3/voltage
* {publish topic}/meter/l3/powerfactor
* {publish topic}/meter/export/reactive
* {publish topic}/meter/export/active
* {publish topic}/meter/import/reactive
* {publish topic}/meter/import/active
* {publish topic}/realtime/import/hour
* {publish topic}/realtime/import/day
* {publish topic}/realtime/import/peak/[1-5] (retain flag)
* {publish topic}/realtime/import/threshold (retain flag)
* {publish topic}/realtime/import/monthmax (retain flag)
* {publish topic}/realtime/export/hour
* {publish topic}/realtime/export/day
* {publish topic}/realtime/capacity/left - Seconds left of the current hour
* {publish topic}/realtime/capacity/projected - kWh this hour will end at if the current power continues
* {publish topic}/realtime/capacity/budget - kWh this hour can use without raising the month max above the current tariff threshold
* {publish topic}/realtime/capacity/headroom - kW that can be added for the rest of the hour and stay within the budget, negative when load must be reduced. Limited by the main fuse
* {publish topic}/realtime/capacity/status - ok, warning (projected within 10% of the budget) or alarm (projected above the budget)
* {publish topic}/services and {publish topic}/event, see [Message formats](https://github.com/UtilitechAS/amsreader-firmware/wiki/Message-formats#services)

Tariff counters are 0 if the meter does not report them. When the meter repeats the previous hour's accumulated values, the accumulated topics are not published for that reading.

If price fetching is enabled or a fixed price is configured, price data is also published. Only when the active price point changes, which is every hour at 60 minute price resolution and every 15 minutes at 15 minute resolution:
* {publish topic}/price/resolution - How many minutes each price point covers, 15 or 60 (retain flag)
* {publish topic}/price/import/[0-n] - Import price for the price point which is active right now (0) and every known point ahead (1-n). Published with an empty payload when the price for that point is unknown (retain flag)
* {publish topic}/price/export/[0-n] - Export price, indexed the same way as import. Only published when the meter has reported export and the price configuration gives export a different price than import (retain flag)
* {publish topic}/price/min - The minimum known price within the next 24 hours (retain flag)
* {publish topic}/price/max - The maximum known price within the next 24 hours (retain flag)
* {publish topic}/price/cheapest/1hr - Timestamp when the cheapest 1hr period starts within the next 24 hours (retain flag)
* {publish topic}/price/cheapest/3hr - Timestamp when the cheapest 3hr period starts within the next 24 hours (retain flag)
* {publish topic}/price/cheapest/6hr - Timestamp when the cheapest 6hr period starts within the next 24 hours (retain flag)

The number of price points published depends on the price resolution and on whether tomorrow's prices are available, so the highest index (n) varies through the day. The `min`, `max` and `cheapest` values are calculated per hour on import prices, also when the price resolution is 15 minutes.

Note that `{publish topic}/price/import/[0-n]` replaced `{publish topic}/price/[0-34]` in version 2.5.0. The old topics are no longer published, but if you used them, any retained values will stay on your broker until you clear them.

### Domoticz
Requires that a Domoticz MQTT-message-broker is setup. HOWTO: https://www.domoticz.com/wiki/MQTT.

Domoticz MQTT payloads will be published to MQTT topic "domoticz/in". The Domoticz MQTT client must therefor be configured to use "domoticz/in as "Topic In Prefix". See https://www.domoticz.com/wiki/MQTT.

The following virtual sensors can currently be used (see: https://www.domoticz.com/wiki/Domoticz_API/JSON_URL's):

* **Electric (Instant+Counter)** Note: Relies on Total energy import "tPI", will not start updating until value is read (once an hour)
* **Ampere** (3 Phase)
* **Voltage** (One per phase)

Create the sensors in Domoticz under Hardware > Dummy > Create virtual sensors, and use the IDX assigned to the sensor as input to the configuration here.

### Home-Assistant
Enables Home-Assistant auto discovery, data is published as JSON that is tailored for the auto discovery configuration.

**NOTE** Auto discovery data is published to topic "homeassistant/sensor", **DO NOT** use this topic as **Publish topic**, please choose another topic (ex amsreader)

Configuration options:
- **Discovery topic prefix** - Option to replace "homeassistant" with a custom topic if this have been changed in your HA config (publish sensors to yourtopic/sensor/ instead of homeassistant/sensor)
- **Hostname for URL** - In case http://myhostname.local/ does not work for you, a custom hostname or IP can be configured here
- **Name tag** - Appends a name tag at end of device name ("AMS reader (My name)") and in front of sensors ("[My name] sensor name")

Please note:
- Some sensors may be zero if there is no data available
- Not all meters report all of these values
- All price and cost related values are only available if price fetching is enabled or a fixed price is configured in [Price configuration](Price-configuration)
- Price sensors for price points that are not known (yet) show unknown
- All entities become unavailable when the reader goes offline from the broker
- Tariff 1/2 counters are not sent in the Home Assistant format

Here is a list of available sensors.
* Status - WiFi RSSI
* Supply volt - The voltage of the devices power source
* Temperature - The average temperature of all attached temperature sensors
* Active import
* L1 active import
* L2 active import
* L3 active import
* Reactive import
* Active export
* L1 active export
* L2 active export
* L3 active export
* Reactive export
* L1 current
* L2 current
* L3 current
* L1 voltage
* L2 voltage
* L3 voltage
* Accumulated active import
* Accumulated active export
* Accumulated reactive import
* Accumulated reactive export
* Power factor
* L1 power factor
* L2 power factor
* L3 power factor
* Import price (All known upcoming price points, with individual sensors). At 60 minute price resolution these are named "Current import price" and "Import price in NN hours", at 15 minute resolution "Import price in NNN minutes"
* Export price (Same as above, but named "Current export price" and "Export price in ..."). Only created when the meter has reported export and the price configuration gives export a different price than import
* Minimum price ahead
* Maximum price ahead
* Cheapest 1hr period ahead
* Cheapest 3hr period ahead
* Cheapest 6hr period ahead
* Month max - Peak maximum this month, based on your configuration in [Threshold configuration](Threshold-configuration)
* Tariff threshold - Current threshold based on the month max and your configuration in [Threshold configuration](Threshold-configuration)
* Capacity hour time left, Capacity hour projected, Capacity hour budget, Capacity headroom, Capacity status - Same as the realtime/capacity values described under [raw mode](#topics-in-raw-mode)
* Meter problem - Binary sensor, on when there is a HAN error or no data from the meter
* Events - Event entity with the types hourly_data_substituted, han_no_data, han_undecodable, han_error, han_restored, price_error and price_ok
* Current hour used - How many kWh used this hour
* Current hour cost - How much did the kWh used this hour cost
* Current hour produced - How many kWh was exported (If you have production)
* Current hour income - How much income for produced kWh (If you have production)
* Current day used
* Current day cost
* Current day produced
* Current day income
* Current month used
* Current month cost
* Current month produced
* Current month income
* Current month peak (1 through 5, depends on how many are configured on tariff settings)


### Commands that can be sent to the subscribe topic

Commands work with the JSON, Raw and Home Assistant payloads (not Domoticz or HEX dump). A command can be sent as plain text (`reboot`) or as JSON (`{"action":"reboot"}`).

- **fwupgrade** - Upgrade to the newest version in the selected [firmware channel](Firmware-Channels). Add a version to install a specific release: `{"action":"fwupgrade","version":"v2.6.0"}`
- **dayplot** - Publishes [day plot data](https://github.com/UtilitechAS/amsreader-firmware/wiki/Message-formats#httpams_hostnamedayplotjson) to {publish topic}/dayplot
- **monthplot** - Publishes [month plot data](https://github.com/UtilitechAS/amsreader-firmware/wiki/Message-formats#httpams_hostnamemonthplotjson) to {publish topic}/monthplot
- **reboot** - Restarts the device. Requires **Allow destructive commands**
- **factoryreset** - Erases all configuration and stored data, and restarts in setup mode. Requires **Allow destructive commands** and must be sent as `{"action":"factoryreset","confirm":true}`

With JSON payloads on ESP32 based readers, the configuration can also be read and changed over MQTT:
- **getconfig** - `{"action":"getconfig"}` publishes the current configuration to {publish topic}/config. Passwords are shown as `***`, but meter encryption and authentication keys and tokens are included
- **setconfig** - `{"action":"setconfig","config":{...}}` changes the configuration, using the same structure as the getconfig output. Only the keys you include are changed. Changes are saved, and the device restarts when network or web settings changed

**NOTE** setconfig is not limited by **Allow destructive commands**, and getconfig exposes your meter keys. Restrict who can publish to the subscribe topic and read the config topic in your broker.