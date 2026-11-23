The price configuration gives you an option to configure additional costs to your energy consumption and/or production. The additional costs are applied in the order they are configured and can also be configured with restrictions:
- Direction
- Day(s) of the week
- Hour(s) of the day(s)
- Date range (from and to)

**Direction**
- **Import** - Only applied to import power (consumed)
- **Export** - Only applied to export power (produced)
- **Both** - Will be applied to both import and export

**Operation**
- **Fixed** A fixed price that will override the current market price
- **+** Additional price, will be added on top of the current price
- **-** Deduction of price, will be subtracted from the current price
- **%** Will add a percentage on top of the price. Useful for VAT

From v2.6.0, fixed prices and the other additions are used and published also when price fetching is disabled or the price server cannot be reached. If fixed prices cover every hour for both import and export, the device does not fetch prices at all.

![Screenshot from 2024-04-20 11-21-05](https://github.com/UtilitechAS/amsreader-firmware/assets/4446828/5a219cb3-3cad-4fb6-886e-742f5cfa6ad2)

