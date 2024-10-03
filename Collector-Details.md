## Collector Details

### sense-collector

Sense Collector is the primary data collector and is responsible for gathering details on the following:
- Voltage, Watts, Hz on the mains, and device-specific wattage details.
- [Sense compatible smart plugs](https://help.sense.com/hc/en-us/articles/360012089393-What-smart-plugs-are-compatible-with-Sense-).

### device-details
Device Details polls the Sense API to gather details on your devices, including:
- avg_duration, avg_monthly_KWH, avg_monthly_cost, avg_monthly_pct, avg_monthly_runs, avg_watts, etc.

### monitor-status
Monitor Status gathers details about the Sense monitor and detection status. The details include:
- emac, ethernet, ip_address, mac, ndt_enabled, online, serial, signal, ssid, status, etc.