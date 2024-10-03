# Sense Collector Environmental Variables

This document provides a detailed explanation of the environmental variables used to configure the Sense Collector Docker container. Each variable is classified as required or optional, with its default value and possible options.

## Environmental Variables

### SENSE_COLLECTOR_API_PASSWORD
- **Description**: The password for authenticating with the Sense API.
- **Required**: Yes
- **Default**: None
- **Options**: User-provided password

### SENSE_COLLECTOR_API_USERNAME
- **Description**: The username (email address) for authenticating with the Sense API.
- **Required**: Yes
- **Default**: None
- **Options**: User-provided email address

### SENSE_COLLECTOR_API_TOKEN_RENEW
- **Description**: Interval (in seconds) renews the Sense API token to maintain an active session.
- **Required**: No
- **Default**: 43200 (12 hours)
- **Options**: Integer value representing seconds

### SENSE_COLLECTOR_HOST_HOSTNAME
- **Description**: The hostname that is running the Docker container. Used in the Collector Info dashboard to know where the Collector is running.
- **Required**: No
- **Default**: None
- **Options**: User-provided hostname

### SENSE_COLLECTOR_INFLUXDB_BUCKET
- **Description**: The bucket name in InfluxDB where data will be stored.
- **Required**: Yes
- **Default**: None
- **Options**: User-provided bucket name

### SENSE_COLLECTOR_INFLUXDB_ORG
- **Description**: The organization name in InfluxDB.
- **Required**: Yes
- **Default**: None
- **Options**: User-provided organization name

### SENSE_COLLECTOR_INFLUXDB_TOKEN
- **Description**: The authentication token for InfluxDB.
- **Required**: Yes
- **Default**: None
- **Options**: User-provided token

### SENSE_COLLECTOR_INFLUXDB_URL
- **Description**: The URL of the InfluxDB instance where data will be written.
- **Required**: Yes
- **Default**: None
- **Options**: User-provided URL

### SENSE_COLLECTOR_LOG_LEVEL_API
- **Description**: Sets the logging level for the API interactions.
- **Required**: No
- **Default**: INFO
- **Options**: DEBUG, INFO, WARNING, ERROR, CRITICAL

### SENSE_COLLECTOR_LOG_LEVEL_GENERAL
- **Description**: Sets the general logging level for the application.
- **Required**: No
- **Default**: INFO
- **Options**: DEBUG, INFO, WARNING, ERROR, CRITICAL

### SENSE_COLLECTOR_LOG_LEVEL_STORAGE
- **Description**: Sets the logging level for storage operations.
- **Required**: No
- **Default**: INFO
- **Options**: DEBUG, INFO, WARNING, ERROR, CRITICAL

### SENSE_COLLECTOR_OUTPUT_RECEIVED_DATA
- **Description**: Enables or disables the output of received Sense API data to a file.
- **Required**: No
- **Default**: false
- **Options**: true, false

### SENSE_COLLECTOR_WS_HEARTBEAT_INTERVAL
- **Description**: Interval (in seconds) between heartbeat messages to keep the WebSocket connection alive.
- **Required**: No
- **Default**: 10
- **Options**: Integer value representing seconds

### SENSE_COLLECTOR_WS_HEARTBEAT_TIMEOUT
- **Description**: Timeout (in seconds) to wait for a heartbeat response before considering the WebSocket connection as dead.
- **Required**: No
- **Default**: 30
- **Options**: Integer value representing seconds

### SENSE_COLLECTOR_WS_RECONNECT_DELAY_INITIAL
- **Description**: Initial delay (in seconds) before reconnecting the WebSocket after a connection loss.
- **Required**: No
- **Default**: 5
- **Options**: Integer value representing seconds

### SENSE_COLLECTOR_WS_RECONNECT_DELAY_CAP
- **Description**: Maximum delay (in seconds) between reconnection attempts.
- **Required**: No
- **Default**: 60
- **Options**: Integer value representing seconds

### SENSE_COLLECTOR_WS_MAX_RETRIES
- **Description**: Maximum number of retries for reconnecting the WebSocket before giving up.
- **Required**: No
- **Default**: 3
- **Options**: Integer value

### SENSE_COLLECTOR_WS_BACKOFF_FACTOR
- **Description**: Factor for exponential backoff between reconnection attempts.
- **Required**: No
- **Default**: 1
- **Options**: Integer value

### SENSE_COLLECTOR_WS_RECONNECT_INTERVAL
- **Description**: Interval (in seconds) between forced WebSocket reconnections to maintain a fresh connection.
- **Required**: No
- **Default**: 840
- **Options**: Integer value representing seconds

### SENSE_COLLECTOR_DEVICE_CACHE_EXPIRY_SECONDS
- **Description**: Duration (in seconds) for which the device data should be cached before it expires.
- **Required**: No
- **Default**: 120
- **Options**: Integer value representing seconds

### SENSE_COLLECTOR_DEVICE_MAX_CONCURRENT_LOOKUPS
- **Description**: Maximum number of concurrent lookups that can be performed for device data.
- **Required**: No
- **Default**: 4
- **Options**: Integer value

### SENSE_COLLECTOR_DEVICE_LOOKUP_DELAY_SECONDS
- **Description**: Delay (in seconds) between consecutive device data lookup requests.
- **Required**: No
- **Default**: 0.5
- **Options**: Float value representing seconds