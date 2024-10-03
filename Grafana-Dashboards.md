Collecting data is only half the fun. Now it's time to provision some Grafana Dashboards to visualize your essential Sense data. You'll find a [folder of dashboards](https://github.com/lux4rd0/sense-collector/dashboards) with collectors and backends split out. You can also use the links/numbers next to each dashboard title to load the dashboards [directly from Grafana](https://grafana.com/grafana/dashboards?search=sense%20collector).

### In General:

Each dashboard has dropdowns at the top that allow you to filter measurements based on devices and plugs. The dropdowns default to "All," but you can select and save preferences.

**Interval**:  A dropdown that provides different smoothing levels helps manage how the graphs look based on the interval of data collected by the Sense Collector. Think of this as a level of "smoothing" based on your chosen time frame and the quantity of data collected.

**Device Status On/Off/Idle**: These three toggles overlay event annotations in the Wattage By Devices panels and the Wattage, Volts, and Hz panels in the Mains Overview dashboard.

**Sense Collector Dashboard Links**: This dropdown in the top right-hand corner provides easy access to the other dashboards in this collection.

**Time Range**: This defaults to "Today so far" but can be updated to any other Relative or Absolute time range. Change the "Interval" dropdown for longer time ranges to smooth out any of the data.

**Dashboard Refresh**: Each dashboard is set to refresh every sixty seconds, but this can be changed or disabled.

### Collector Info - [14734](https://grafana.com/grafana/dashboards/14734)

<center><img src="https://github.com/lux4rd0/sense-collector/raw/main/images/sense_collector-screen_shot-collector_info.jpg"></center>

**Collector Info**:  This dashboard provides observability into how the Sense Collector functions alongside metrics related to the host's performance. It helps understand the performance of the main collector functions to assist with troubleshooting.

**Epoch Time Difference**: Helps determine if your hosts can keep up with processing messages from the Sense monitor. It provides the difference between the host and epoch times received in the Sense monitor data. Negative numbers mean the Sense monitor is ahead of the hosts. Positive numbers mean the host is behind the Sense monitor. If the drift trends positively, it may also mean there's just time clock drift. Ensure you monitor the NTP time sync on both your host and Sense if there's a large discrepancy.

**CPU, Load Average, Memory Utilization**:  These panels show host-level details and are not specific to the performance of the docker container. Per Process CPU Usage, Netstat, and Processes are particular to the container.

**Collector Starts**: Provide the last time the container and process were started.  Because Sense times out the connection, it is reset every fifteen minutes.

### Device Overview - [14735](https://grafana.com/grafana/dashboards/14735)

<center><img src="https://github.com/lux4rd0/sense-collector/raw/main/images/sense_collector-screen_shot-device_overview.jpg"></center>

**Device Overview** is the main dashboard for Sense Collector. Here, you'll see several sections about the device's overall details.

**Current Wattage**: A Bubble Chart showing current wattage usage by device. Larger circles represent higher wattage consumption.

**Wattage By Device (Stacked)**: Wattage overtime per device. The graph is stacked to represent total household wattage.

**Device Status**: This is a State Timeline representing event data from the Sensor Monitor over time. It currently represents three states: On, Off, and Idle.

**Event Timeline**: This table view shows each device's state change.

**Device Details - Average**: This is a table view of current data representing the current state, state time, watts in use, average, and always on makeup. Average duration, monthly kWh, percent, and the number of runs are also listed. This table defaults to being sorted by "Watts (In Use)."

**Device Details - Current Month**: Shows the number of runs per device since the start of the current month.

**Device Details - Yearly**: This section shows each device's calculated kWh and costs. The text next to each device provides details on how the costs are calculated, such as "Based on the last 30 days," "Based on the last 7 days," or "Based on last season."

**Smart Device Details**: If you have any of the [Sense compatible](https://help.sense.com/hc/en-us/articles/360012089393-What-smart-plugs-are-compatible-with-Sense-) smart plugs, they will be listed here as well. Open up this row to display the voltages and amps measured by each plug. There's another measurement (Who Knows By Plugs), but I don't know what it does yet.

**Always On Devices**: This shows which devices the Sense monitor has detected have an Always On wattage component. This may be different from actual wattage and tends to update less frequently.

> **Notice**: This Grafana dashboard uses the community visualization [Bubble Chart](https://grafana.com/grafana/plugins/digrich-bubblechart-panel/) panel plugin. 

### Mains Overview - [14736](https://grafana.com/grafana/dashboards/14736)

<center><img src="https://github.com/lux4rd0/sense-collector/raw/main/images/sense_collector-screen_shot-mains_overview.jpg"></center>

**Mains Overview** provides three panels showing Wattage (Stacked), Voltages, and Frequency. Dropdowns at the top of the dashboard show Leg 1, Leg 2, or both together. Device Status On, Off, and Idle event annotations may be toggled on or off.

### Monitor & Detection - [14737](https://grafana.com/grafana/dashboards/14737)

<center><img src="https://github.com/lux4rd0/sense-collector/raw/main/images/sense_collector-screen_shot-monitor_and_detection.jpg"></center>

The **Monitor & Detection** dashboard provides observability of the monitor itself.

**Device Detection Status**:  Represents Device Detection Status for both "Found" and "In Progress" devices.

**Wifi Signal Strength - RSSI**: Represents the Wifi signal strength of your Sense monitor.

**Monitor Details**: This panel shows current information about Online status, General Status, Learning Progress, IP Address, MAC Address, Wi-Fi SSID, Wi-Fi strength, Ethernet, NDT Enabled, and software version. 

## Grafana Datasource

This collector uses InfluxQL, and for the dashboards to function, you need to create a data source in Grafana using the credentials you set in InfluxDB V2. More details can be found on the InfluxDB V2 Web site:

https://docs.influxdata.com/influxdb/v2/tools/grafana/?t=InfluxQL#configure-your-influxdb-connection

The biggest change here is:

 - Configure InfluxDB authentication:
   
   **Token authentication**
   Under **Custom HTTP Headers**, select **Add Header**. Provide your InfluxDB API token:
   
   **Header**: Enter `Authorization`
   
   **Value**: Use the `Token` schema and provide your InfluxDB API token. For example:
   
       Token y0uR5uP3rSecr3tT0k3n

## Multiple Devices

The Sense Collector and dashboards currently only support a single Sense instance. Please let me know if you have more than one Sense device and are interested in having multiple devices supported.

### Time Zone Variable

A TZ variable is used when running the Docker container based on the value returned during the initial docker-compose configuration scripts. It's not currently in use in any of the current dashboards.