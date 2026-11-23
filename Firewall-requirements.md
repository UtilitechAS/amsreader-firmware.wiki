The device can exist with no internet connection, but it depends on your configuration. Price fetching requires at least one opening and NTP can require an opening if the NTP server is outside your network.

| Name | FQDN | Port | Protocol | Mime type |
|-|-|-|-|-|
| Price fetch with ENTSO-E API key | web-api.tp.entsoe.eu | 443/tcp | HTTP/SSL | text/xml |
| Price fetch with ENTSO-E API key | data.norges-bank.no | 443/tcp | HTTP/SSL |  application/xml |
| Price fetch without ENTSO-E API key | hub.amsleser.no | 80/tcp | HTTP |  application/octet-stream |
| Firmware upgrade and language files | hub.amsleser.no | 80/tcp | HTTP | application/octet-stream, application/json |
| NTP | _configuration dependent_ | 123/udp | NTP |
| amsleser.cloud | cloud.amsleser.no | 7443/udp, 7443/tcp, 80/tcp | Proprietary or HTTP | Encrypted data |
| Flexpartner.Energy (ESP32) | mqtt.sandtime.energy | 8883/tcp | MQTT/SSL | JSON |
