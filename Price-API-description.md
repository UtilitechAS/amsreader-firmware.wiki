When you enable price fetching, the unit will contact our price server to fetch prices. The data is fetched on boot as well as a random number of minutes after 13:00 CE(S)T. This randomization is used to distribute the load on the server.

If you specify a ENTSO-E API key, the unit will contact ENTSO-E directly to fetch prices. Those prices are given in EUR, so the unit will also contact Norges Bank public API to resolve exchange rate. This rate is fetched once per day.
If fixed prices in [Price configuration](Price-configuration) cover every hour of today and tomorrow, for both import and export, the unit does not contact the price server at all. If the price server cannot be reached, fixed prices are still used and published.
