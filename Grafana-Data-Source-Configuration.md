## Grafana Datasource

This collector uses InfluxQL, and for the dashboards to function, you need to create a data source in Grafana using the credentials set in InfluxDB V2.

### InfluxDB Authentication:

- **Token authentication**: Under **Custom HTTP Headers**, select **Add Header**.
- **Header**: Enter `Authorization`
- **Value**: Use the `Token` schema and provide your InfluxDB API token.

Example:
```
Token y0uR5uP3rSecr3tT0k3n
```