* **Hostname** - Unique name for this device, mainly used for network identification. Limited to ASCII characters
* **Time zone** - Your time zone
* **Price region** - What region do you want prices from, [see a map](https://data.nordpoolgroup.com/map?deliveryDate=latest&currency=EUR&market=DayAhead&mapDataType=Price&resolution=60)
  * Some extra regions for Norway have been added in v2.3 that reflects prices where support from the government have been factored in
  * From v2.6.0 the list contains the bidding zones ENTSO-E publishes day-ahead prices for, which adds several regions. If you used "Germany" or "Great Britain" before v2.6.0, select your region again: Germany is now "Germany / Luxembourg", and Great Britain is no longer available
* **Currency** - What currency do you want to output prices in
* **Configure price** - A way to customize the price for both import and export
* **Enable price fetch from remote server** - Tick this to enable price fetching. Prices are fetched from a dedicated amsleser.no server. Fetching directly from ENTSO-E with your own API key is currently disabled (see [issue #1030](https://github.com/UtilitechAS/amsreader-firmware/issues/1030))
* **ENTSO-E API key** - Optional; if you would like to fetch prices directly from our source, [read documentation how to aquire](https://transparency.entsoe.eu/content/static_content/Static%20content/web%20api/Guide.html#_authentication_and_authorisation)
* **Security** - Level of security used for the user interface. Together with **Username** and **Password**, this will enable authentication
  * Only configuration - Only apply security to configuration section
  * Everything - Require login for both configuration and views
* **Context** - If you have secured your device behind a web proxy and set a path for it, set this here as well. F.ex. if you proxy from https://mydomain.tld/amsreader, you should set "amsreader" as the context.