## JSON payload sent to MQTT

### System data
```
{
    "id" : "",
    "name" : "",
    "up" : 0,
    "vcc" : 0.000,
    "rssi": 0,
    "temp": 0.00,
    "version": "",
    "problem": 0     # 1 when there is a HAN error or no data from the meter
}
```

### List 1
```
{
    "id" : "",       # WiFi MAC address
    "name" : "",     # MQTT Client ID
    "up" : 0,        # Uptime in seconds
    "t" : 0,         # Package timestamp in unixtime
    "vcc" : 0.000,   # ESP voltage
    "rssi": 0,       # WiFi RSSI
    "temp": 0.00,    # Temperature
    "data" : {       # Data extracted from MBUS datagram
        "P" : 0      # Active power
    },
    "realtime" : {   # Data from realtime calculator
        "h" : 0.00,  # Consumption this hour
        "d" : 0.0,   # Consumption total today
        "t" : 0,     # Current active month threshold
        "x" : 0.00,  # Maximum usage for a single hour this month,
        "he" : 0.00, # Export this hour
        "de" : 0.00, # Export total today
        "hl" : 0,    # Seconds left of the current hour
        "hp" : 0.000,# Projected consumption this hour at current power (kWh)
        "hb" : 0.00, # Hour budget for the capacity tariff (kWh)
        "hh" : 0.00, # Headroom, power that can be added for the rest of the hour (kW, negative = reduce)
        "hs" : "ok"  # Capacity status: ok, warning or alarm
    }
}
```

### List 2
```
{
    "id" : "",       # WiFi MAC address
    "name" : "",     # MQTT Client ID
    "up" : 0,        # Uptime in seconds
    "t" : 0,         # Package timestamp in unixtime
    "vcc" : 0.000,   # ESP voltage
    "rssi": 0,       # WiFi RSSI
    "temp": 0.00,    # Temperature
    "data" : {       # Data extracted from MBUS datagram
        "lv" : "",   # List version
        "id" : "",   # Meter ID
        "type" : "", # Meter model
        "P" : 0,     # Active import
        "Q" : 0,     # Reactive import
        "PO" : 0,    # Active export
        "QO" : 0,    # Reactive export
        "I1" : 0.00, # L1 current
        "I2" : 0.00, # L2 current
        "I3" : 0.00, # L3 current
        "U1" : 0.00, # L1 voltage
        "U2" : 0.00, # L2 voltage
        "U3" : 0.00  # L3 voltage
    },
    "realtime" : {   # Data from realtime calculator
        "h" : 0.00,  # Consumption this hour
        "d" : 0.0,   # Consumption total today
        "t" : 0,     # Current active month threshold
        "x" : 0.00,  # Maximum usage for a single hour this month,
        "he" : 0.00, # Export this hour
        "de" : 0.00, # Export total today
        "hl" : 0,    # Seconds left of the current hour
        "hp" : 0.000,# Projected consumption this hour at current power (kWh)
        "hb" : 0.00, # Hour budget for the capacity tariff (kWh)
        "hh" : 0.00, # Headroom, power that can be added for the rest of the hour (kW, negative = reduce)
        "hs" : "ok"  # Capacity status: ok, warning or alarm
    }
}
```

### List 3
```
{
    "id" : "",       # WiFi MAC address
    "name" : "",     # MQTT Client ID
    "up" : 0,        # Uptime in seconds
    "t" : 0,         # Package timestamp in unixtime
    "vcc" : 0.000,   # ESP voltage
    "rssi": 0,       # WiFi RSSI
    "temp": 0.00,    # Temperature
    "data" : {       # Data extracted from MBUS datagram
        "lv" : "",   # List version
        "id" : "",   # Meter ID
        "type" : "", # Meter model
        "P" : 0,     # Active import
        "Q" : 0,     # Reactive import
        "PO" : 0,    # Active export
        "QO" : 0,    # Reactive export
        "I1" : 0.00, # L1 current
        "I2" : 0.00, # L2 current
        "I3" : 0.00, # L3 current
        "U1" : 0.00, # L1 voltage
        "U2" : 0.00, # L2 voltage
        "U3" : 0.00  # L3 voltage
        "tPI" : 0.0, # Accumulated active import
        "tPIT1" : 0.0, # Accumulated active import, tariff 1
        "tPIT2" : 0.0, # Accumulated active import, tariff 2
        "tPO" : 0.0, # Accumulated active export
        "tPOT1" : 0.0, # Accumulated active export, tariff 1
        "tPOT2" : 0.0, # Accumulated active export, tariff 2
        "tQI" : 0.0, # Accumulated reactive import
        "tQO" : 0.0, # Accumulated reactive export
        "rtc" : 0    # Meter timestamp
    },
    "realtime" : {   # Data from realtime calculator
        "h" : 0.00,  # Consumption this hour
        "d" : 0.0,   # Consumption total today
        "t" : 0,     # Current active month threshold
        "x" : 0.00,  # Maximum usage for a single hour this month,
        "he" : 0.00, # Export this hour
        "de" : 0.00, # Export total today
        "hl" : 0,    # Seconds left of the current hour
        "hp" : 0.000,# Projected consumption this hour at current power (kWh)
        "hb" : 0.00, # Hour budget for the capacity tariff (kWh)
        "hh" : 0.00, # Headroom, power that can be added for the rest of the hour (kW, negative = reduce)
        "hs" : "ok"  # Capacity status: ok, warning or alarm
    }
}
```

Tariff counters are 0 if the meter does not report them. When the meter repeats the previous hour's accumulated values, that reading is sent as List 2. In JSON flat mode the realtime values are prefixed `rt_`.

### List 4
```
{
    "id" : "",       # WiFi MAC address
    "name" : "",     # MQTT Client ID
    "up" : 0,        # Uptime in seconds
    "t" : 0,         # Package timestamp in unixtime
    "vcc" : 0.000,   # ESP voltage
    "rssi": 0,       # WiFi RSSI
    "temp": 0.00,    # Temperature
    "data" : {       # Data extracted from MBUS datagram
        "lv" : "",   # List version
        "id" : "",   # Meter ID
        "type" : "", # Meter model
        "P" : 0,     # Active import
        "Q" : 0,     # Reactive import
        "PO" : 0,    # Active export
        "QO" : 0,    # Reactive export
        "I1" : 0.00, # L1 current
        "I2" : 0.00, # L2 current
        "I3" : 0.00, # L3 current
        "U1" : 0.00, # L1 voltage
        "U2" : 0.00, # L2 voltage
        "U3" : 0.00  # L3 voltage
        "PF" : 0.00, # Power factor
        "PF1" : 0.00,# Power factor phase 1
        "PF2" : 0.00,# Power factor phase 2
        "PF3" : 0.00,# Power factor phase 3
        "tPI" : 0.0, # Accumulated active import
        "tPIT1" : 0.0, # Accumulated active import, tariff 1
        "tPIT2" : 0.0, # Accumulated active import, tariff 2
        "tPO" : 0.0, # Accumulated active export
        "tPOT1" : 0.0, # Accumulated active export, tariff 1
        "tPOT2" : 0.0, # Accumulated active export, tariff 2
        "tQI" : 0.0, # Accumulated reactive import
        "tQO" : 0.0, # Accumulated reactive export
        "rtc" : 0    # Meter timestamp
    },
    "realtime" : {   # Data from realtime calculator
        "h" : 0.00,  # Consumption this hour
        "d" : 0.0,   # Consumption total today
        "t" : 0,     # Current active month threshold
        "x" : 0.00,  # Maximum usage for a single hour this month,
        "he" : 0.00, # Export this hour
        "de" : 0.00, # Export total today
        "hl" : 0,    # Seconds left of the current hour
        "hp" : 0.000,# Projected consumption this hour at current power (kWh)
        "hb" : 0.00, # Hour budget for the capacity tariff (kWh)
        "hh" : 0.00, # Headroom, power that can be added for the rest of the hour (kW, negative = reduce)
        "hs" : "ok"  # Capacity status: ok, warning or alarm
    }
}
```

### Prices
Published every time the active price point changes, which is every hour at 60 minute price resolution and every 15 minutes at 15 minute resolution, and also at boot and when new prices have been fetched. Requires price fetching or a fixed price in [Price configuration](Price-configuration). Price points that depend on a dynamic price the device does not have are `null`, also in the middle of the array (for example when a fixed price covers only some hours).
```
{
    "id" : "B4:E6:2D:97:17:91",                  # WiFi MAC address
    "prices" : {
        "import" : [                             # Import prices, first element is the price point which is active right now
            0.9795,                              # Price right now
            0.9158,                              # Price for the next point
            0.8637,                              # and so on...
            null                                 # Price for this point is unknown
        ],
        "export" : [                             # Export prices, indexed the same way as import. Only present when export prices differ from import prices
            0.7795,
            0.7158
        ],
        "min" : 0.0000,                          # Lowest known price ahead
        "max" : 0.0000,                          # Highest known price ahead
        "cheapest1hr" : "2022-01-01T00:00:00Z",  # Timestamp for cheapest hour
        "cheapest3hr" : "2022-01-01T00:00:00Z",  # Timestamp for cheapest combined 3 hour period
        "cheapest6hr" : "2022-01-01T00:00:00Z"   # Timestamp for cheapest combined 6 hour period
    }
}
```

The arrays are relative to the current time, the first element is always the price point which is active right now, and the last element is the last price point which is known. How much time each element covers depends on the price resolution. At 60 minute resolution the array holds at most 24 elements, or 48 once tomorrow's prices have been published. At 15 minute resolution the numbers are 96 and 192. The resolution itself is not part of this payload, use `importprice.json` from the HTTP API below if you need it.

`export` is only included when the meter has reported export, and the price configuration gives export a different price than import. When it is not present, the import prices apply in both directions.

`min`, `max` and the three `cheapest` timestamps are calculated per hour on import prices, also when the price resolution is 15 minutes.

In JSON flat mode the arrays cannot be represented, so prices are still given per hour, relative to the current hour: `pr_0` for the current hour through `pr_37`, followed by `pr_min`, `pr_max`, `pr_cheapest1hr`, `pr_cheapest3hr` and `pr_cheapest6hr`. At 15 minute resolution the price for an hour is the average of the price points within that hour, and export prices are not available in this mode.

### Firmware upgrade
```
{
    "installed_version": "v2.4.9",
    "latest_version": "v2.4.10",
    "title": "amsreader firmware",
    "release_url": "https://github.com/UtilitechAS/amsreader-firmware/releases",
    "release_summary": "New version v2.4.10 is available",
    "update_percentage": null
}
```

### Services
Published to {publish topic}/services with retain flag, when a service changes state and at least every 60s. Sent for all payload formats.
```
{
    "services" : [
        { "k" : "han", "s" : 1, "e" : 0, "d" : "" },  # One entry per active service
        { "k" : "mqtt", "s" : 1, "e" : 0, "d" : "" }
    ]
}
```
* `k` - Service: `han` (meter), `mqtt`, `mqtt_c` (custom MQTT connector in custom builds), `mqtt_es` (Flexpartner.Energy), `price`, `ntp`, `cloud`, `zc` (ZmartCharge)
* `s` - State: 0 disabled, 1 OK, 2 connecting or waiting, 3 error
* `e` - Last error code
* `d` - Detail, for example meter model, MQTT host, price region or NTP server

### Events
Published to {publish topic}/event without retain flag, when something happens. Sent for all payload formats.
```
{
    "event_type" : "han_no_data",
    "up" : 0,        # Uptime in seconds
    "t" : 0,         # Timestamp in unixtime
    "code" : 0       # Error code
}
```
`event_type` is one of `han_no_data`, `han_undecodable`, `han_error`, `han_restored`, `price_error`, `price_ok` (all with `code`) or `hourly_data_substituted` (with `hour`, `day` and `fill`, which is `estimate` or `split`, instead of `code`). `hourly_data_substituted` is sent when the meter repeated the previous hour's accumulated values and the device filled in that hour itself.



## HTTP API JSON

### http://<ams_hostname>/data.json
```
{
    "im" : 0,            # Maximum power consuption (calculated from fuse size)
    "om" : 0,            # Maximum power production
    "mf" : 0,            # Main fuse size
    "i" : 0,             # Active import
    "e" : 0,             # Active export
    "w" : 0,             # Combined active import and export
    "ri" : 0,            # Reactive import
    "re" : 0,            # Reactive export
    "ic" : 0.0,          # Accumulated import
    "ec" : 0.0,          # Accumulated export
    "ict1" : 0.0,        # Accumulated import, tariff 1
    "ict2" : 0.0,        # Accumulated import, tariff 2
    "ect1" : 0.0,        # Accumulated export, tariff 1
    "ect2" : 0.0,        # Accumulated export, tariff 2
    "ric" : 0.0,         # Accumulated reactive import
    "rec" : 0.0,         # Accumulated reactive export
    "l1" : {             # Phase 1
        "u" : 0.00,      # Voltage
        "i" : 0.00,      # Amperage
        "p" : 0,         # Active Power
        "q" : 0,         # Reactive power
        "f" : 0.00       # Power factor
    },
    "l2" : {             # Phase 2
        "u" : 0.00,      # Voltage
        "i" : 0.00,      # Amperage
        "p" : 0,         # Active Power
        "q" : 0,         # Reactive power
        "f" : 0.00,      # Power factor
        "e" :%s          # Indicator if L2 current is present
    },
    "l3" : {             # Phase 3
        "u" : 0.00,      # Voltage
        "i" : 0.00,      # Amperage
        "p" : 0,         # Active Power
        "q" : 0,         # Reactive power
        "f" : 0.00       # Power factor
    },
    "f" : 0.00,          # Power factor
    "v" : 0.00,          # ESP voltage
    "r" : 0,             # WiFi RSSI
    "t" : 0.0,           # Temperature
    "u" : 0,             # Uptime in seconds
    "m" : 0,             # Free memory in bytes
    "em" : 0,            # ESP status
    "hm" : 0,            # HAN status
    "wm" : 0,            # WiFi status
    "mm" : 0,            # MQTT status
    "me" : 0,            # Last MQTT error
    "sa" : 0,            # Worst state of all services (0 disabled, 1 OK, 2 connecting, 3 error)
    "p" : 0.00,          # Current import price
    "px" : 0.00,         # Current export price
    "mt" : 0,            # Meter type
    "ds" : 0,            # Distribution system
    "ea" : {             # Energy accounting
        "x" : 0.0,       # Max average of configured amount of hours
        "p" : [0.0, 0.0],# Peak hourly consumption this month. Relates to Norwegian tariff
        "t" : 0,         # Current active month threshold
        "h" : {          # Real time calculation this hour
            "u" : 0.00,  # Consumption
            "c" : 0.00,  # Cost
            "p" : 0.00,  # Production
            "i" : 0.00   # Income
        },
        "d" : {          # Real time calculation today
            "u" : 0.00,  # Consumption
            "c" : 0.00,  # Cost
            "p" : 0.00,  # Production
            "i" : 0.00   # Income
        },
        "m" : {          # Real time calculation this month
            "u" : 0.00,  # Consumption
            "c" : 0.00,  # Cost
            "p" : 0.00,  # Production
            "i" : 0.00   # Income
        }
    },
    "c" : 0              # Clock
}
```

### http://<ams_hostname>/importprice.json
### http://<ams_hostname>/exportprice.json
Both endpoints return the same structure, the only difference is which direction the prices apply to.
```
{
    "currency": "NOK",                   # The currency unit for the prices
    "source": "EOE",                     # What source the prices was fetched from. (EOE = ENTSO-E, EDS = Energi Data Service, HKS = Hvakosterstrommen.no)
    "resolution": 15,                    # Number of minutes each price point covers, either 15 or 60
    "direction": "import",               # "import" for importprice.json, "export" for exportprice.json
    "cursor": 73,                        # Index in the "prices" array of the price point which is active right now
    "importExportPriceDifferent": false, # If false, exportprice.json returns the same values as importprice.json
    "prices": [                          # All price points for today, and tomorrow when available
        0.9795,                          # Price for the first point of today, starting at 00:00
        0.9158,                          # Price for the second point, 00:15 at 15 minute resolution
        0.8637,                          # and so on...
        null                             # Price for this point is unknown
    ]
}
```

Note that the array is anchored to midnight, not to the current time. The first element is always the price point starting at 00:00 today, in the time zone the prices are published in (CE(S)T for ENTSO-E regions). Use `cursor` to find the price which is active right now, `prices[cursor+1]` for the next one, and so on.

The number of elements depends on the resolution, and on whether tomorrow's prices have been published yet:

| Resolution | Today only | Today and tomorrow |
| --- | --- | --- |
| 60 minutes | 24 | 48 |
| 15 minutes | 96 | 192 |

Price points which are not known are given as `null`. If no prices are available at all, the endpoint responds with `404 Not Found`.

### http://<ams_hostname>/energyprice.json
This endpoint is deprecated and kept for backwards compatibility. Use `importprice.json` and `exportprice.json` described above instead, they support 15 minute resolution and are more compact.

Prices are given per hour, relative to the current hour. At 15 minute resolution, the price given for an hour is the average of the price points within that hour.
```
{
    "currency": "NOK",   # The currency unit for the prices
    "source": "EOE",     # What source the prices was fetched from. (EOE = ENTSO-E, EDS = Energi Data Service, HKS = Hvakosterstrommen.no)
    "00": 1.3967,        # Price for current hour
    "01": 1.3756,        # Price for next hour
    "02": 1.3687,        # Price in two hours
    "03": 1.3586,        # and so on...
    "04": 1.3656,
    "05": 1.3898,
    "06": 1.3975,
    "07": 1.3771,
    "08": 1.5074,
    "09": 1.5368,
    "10": 1.3063,
    "11": 1.2278,
    "12": 1.1522,
    "13": 1.0898,
    "14": 0.9210,
    "15": null,          # Price for this hour is unknown
    "16": null,
    "17": null,
    "18": null,
    "19": null,
    "20": null,
    "21": null,
    "22": null,
    "23": null,
    "24": null,
    "25": null,
    "26": null,
    "27": null,
    "28": null,
    "29": null,
    "30": null,
    "31": null,
    "32": null,
    "33": null,
    "34": null,
    "35": null
}
```

### http://<ams_hostname>/dayplot.json
```
{
    "i00": 4.91, # Import at UTC hour 0, CET hour 1, CEST hour 2
    "i01": 4.92, # Import at UTC hour 1
    "i02": 4.91, # and so on...
    "i03": 4.92,
    "i04": 4.94,
    "i05": 3.47,
    "i06": 1.10,
    "i07": 1.04,
    "i08": 0.70,
    "i09": 0.30,
    "i10": 0.34,
    "i11": 1.53,
    "i12": 1.42,
    "i13": 2.05,
    "i14": 0.90,
    "i15": 0.89,
    "i16": 0.90,
    "i17": 1.06,
    "i18": 1.29,
    "i19": 1.60,
    "i20": 2.27,
    "i21": 1.19,
    "i22": 1.11,
    "i23": 0.74,
    "e00": 0.00, # Export at UTC hour 0
    "e01": 0.00, # and so on...
    "e02": 0.00,
    "e03": 0.00,
    "e04": 0.00,
    "e05": 0.00,
    "e06": 0.00,
    "e07": 0.00,
    "e08": 0.00,
    "e09": 0.00,
    "e10": 0.00,
    "e11": 0.00,
    "e12": 0.00,
    "e13": 0.00,
    "e14": 0.00,
    "e15": 0.00,
    "e16": 0.00,
    "e17": 0.00,
    "e18": 0.00,
    "e19": 0.00,
    "e20": 0.00,
    "e21": 0.00,
    "e22": 0.00,
    "e23": 0.00
}
```

### http://<ams_hostname>/monthplot.json
```
{
    "i01": 22.18, # Import for first day of the month (ex. 01.01.2023)
    "i02": 46.66, # Import for the second day
    "i03": 45.38, # and so on...
    "i04": 32.02,
    "i05": 38.53,
    "i06": 30.46,
    "i07": 15.66,
    "i08": 23.59,
    "i09": 20.64,
    "i10": 42.78,
    "i11": 54.78,
    "i12": 30.84,
    "i13": 30.84,
    "i14": 30.84,
    "i15": 30.84,
    "i16": 30.84,
    "i17": 51.91,
    "i18": 29.73,
    "i19": 29.73,
    "i20": 27.56,
    "i21": 46.39,
    "i22": 63.33,
    "i23": 24.21,
    "i24": 19.85,
    "i25": 22.14,
    "i26": 22.50,
    "i27": 47.31,
    "i28": 48.27,
    "i29": 45.82,
    "i30": 31.02,
    "i31": 18.83,
    "e01": 0.00, # Export for first day of the month
    "e02": 0.00, # and so on...
    "e03": 0.00,
    "e04": 0.00,
    "e05": 0.00,
    "e06": 0.00,
    "e07": 0.00,
    "e08": 0.00,
    "e09": 0.00,
    "e10": 0.00,
    "e11": 0.00,
    "e12": 0.00,
    "e13": 0.00,
    "e14": 0.00,
    "e15": 0.00,
    "e16": 0.00,
    "e17": 0.00,
    "e18": 0.00,
    "e19": 0.00,
    "e20": 0.00,
    "e21": 0.00,
    "e22": 0.00,
    "e23": 0.00,
    "e24": 0.00,
    "e25": 0.00,
    "e26": 0.00,
    "e27": 0.00,
    "e28": 0.00,
    "e29": 0.00,
    "e30": 0.00,
    "e31": 0.00
}
```