* **Hostname** - Unique name for this device, mainly used for network identification. Limited to ASCII characters
* **Time zone** - Your time zone
* **Price region** - What region do you want prices from, [see a map](https://www.nordpoolgroup.com/en/Market-data1/#/nordic/map)
* **Currency** - What currency do you want to output prices in
* **Fixed price** - If you have a fixed price for energy. Will be used for realtime calculations and the price display inside the power gauge. Price graph for your region can coexist with this setting.
* **Multiplier** - Normally set to 1.0, but if you f.ex. want to add 25% tax, set 1.25.
* **Enable price fetch from remote server** - Tick this to enable price fetching. If no ENTSO-E API key exists, it will contact a dedicated amsleser.no server to fetch prices. If a ENTSO-E API key is defined, prices will be fetched directly from them
* **ENTSO-E API key** - Optional; if you would like to fetch prices directly from our source, [read documentation how to aquire](https://transparency.entsoe.eu/content/static_content/Static%20content/web%20api/Guide.html#_authentication_and_authorisation)
* **Security** - Level of security used for the user interface. Together with **Username** and **Password**, this will enable authentication
  * Only configuration - Only apply security to configuration section
  * Everything - Require login for both configuration and views

