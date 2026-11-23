**NOTE:** Fetching prices directly from ENTSO-E is currently disabled in the firmware, and the API key field cannot be used (see [issue #1030](https://github.com/UtilitechAS/amsreader-firmware/issues/1030)). Prices are fetched from the amsleser.no price server instead. The description below applies if it is enabled again.

**NOTE:** Using this feature requires more than 30k available system memory. This is currently not possible to achieve with esp8266, so this is only available with esp32.

* **Token** - API token received from Entso-E, [read documentation how to aquire](https://transparency.entsoe.eu/content/static_content/Static%20content/web%20api/Guide.html#_authentication_and_authorisation)
* **Region** - What region do you want prices from, [see a map](https://www.nordpoolgroup.com/Market-data1/#/nordic/map)
* **Currency** - What currency do you want to output prices in
* **Multiplier** - Normally set to 1.0, but if you f.ex. want to add 25% tax, set 1.25, or even 125 if you also want to scale to subunit of your currency
