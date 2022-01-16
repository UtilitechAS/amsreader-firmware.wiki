## JSON payload sent to MQTT

### List 1
```
{
    "id" : "",     # WiFi MAC address
    "name" : "",   # MQTT Client ID
    "up" : 0,      # Uptime in seconds
    "t" : 0,       # Package timestamp in unixtime
    "vcc" : 0.000, # ESP voltage
    "rssi": 0,     # WiFi RSSI
    "temp": 0.00,  # Temperature
    "data" : {     # Data extracted from MBUS datagram
        "P" : 0    # Active power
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
        "tPO" : 0.0, # Accumulated active export
        "tQI" : 0.0, # Accumulated reactive import
        "tQO" : 0.0, # Accumulated reactive export
        "rtc" : 0    # Meter timestamp
    }
}
```

## http://<ams_hostname>/data.json
```
{
    "im" : 0,    # Maximum power consuption (calculated from fuse size)
    "om" : 0,    # Maximum power production
    "mf" : 0,    # Main fuse size
    "i" : 0,     # Active import
    "e" : 0,     # Active export
    "ri" : 0,    # Reactive import
    "re" : 0,    # Reactive export
    "ic" : 0.0,  # Accumulated import
    "ec" : 0.0,  # Accumulated export
    "ric" : 0.0, # Accumulated reactive import
    "rec" : 0.0, # Accumulated reactive export
    "u1" : 0.0,  # L1 voltage
    "u2" : 0.0,  # L2 voltate
    "u3" : 0.0,  # L3 voltage
    "i1" : 0.00, # L1 current
    "i2" : 0.00, # L2 current
    "i3" : 0.00, # L3 current
    "f" : 0.00,  # Power factor
    "f1" : 0.00, # L1 power factor
    "f2" : 0.00, # L2 power factor
    "f3" : 0.00, # L3 power factor
    "v" : 0.00,  # ESP voltage
    "r" : 0,     # WiFi RSSI
    "t" : 0.0,   # Temperature
    "u" : 0,     # Uptime in seconds
    "m" : 0,     # Free memory in bytes
    "em" : 0,    # ESP status
    "hm" : 0,    # HAN status
    "wm" : 0,    # WiFi status
    "mm" : 0,    # MQTT status
    "me" : 0,    # Last MQTT error
    "p" : 0.00,  # Current hour price,
    "c" : 0,     # Internal clock
    "mt" : 0     # Meter type
    "ds" : 0     # Distribution system
}
```