---
title: "Latest Location API"
type: "projects"
parent: "API Documentation"
weight: 10
since: "v1.6.0"
---
|since|v1.6.0|.version-badge|

The Latest Location API endpoint allows you to verify if location data is actively flowing into Reitti for a specific user.

### Endpoint

```
GET /api/v1/latest-location
```

### Usage

This endpoint is particularly useful for:

- **Scripting**: Automated checks to ensure location tracking is working
- **Home Assistant Automations**: Create automations based on location data availability
- **Alerting Systems**: Set up notifications when location data stops flowing
- **Monitoring**: Regular health checks of your location tracking setup

### Authentication

Include your API token either as a header or query parameter:

```bash
# Using header
curl -H "X-API-TOKEN: your-api-token" https://your-reitti-instance/api/v1/latest-location

# Using query parameter
curl https://your-reitti-instance/api/v1/latest-location?token=your-api-token
```

### Query Parameters

| Parameter | Type   | Required | Description                                                                            |
|-----------|--------|----------|----------------------------------------------------------------------------------------|
| `since`   | string | No       | ISO 8601 datetime. When set, only points tracked at or after this time are considered. |

### Response

The endpoint returns a JSON response with information about the latest location data:

```json
{
  "hasLocation": true,
  "measurements": {
    "timestampMs": 1793950958716,
    "ageMs": 951906899
  },
  "point": {
    "accuracyMeters": 10.0,
    "elevationMeters": null,
    "latitude": 53.86323511,
    "longitude": 10.70114815,
    "timestamp": "2026-11-06T07:42:38.716Z",
    "valid": true
  }
}
```

#### Response Fields

- **point** (object, optional): The latest location point. Present only when `hasLocation` is `true`. Contains
  `latitude`, `longitude`, `timestamp`, `accuracyMeters`, `elevationMeters`, and `valid`.
- **hasLocation** (boolean): Indicates whether any location data exists for the user. If `false`, the `point` field will
  be absent.
- **measurements** (object, optional): If the latest point is available, this contains `timestampMs` and `ageMs`, which can 
  be used in integrations to not have to calculate them.

### Examples

#### Uptime Kuma

You can monitor your location tracking reliability using [Uptime Kuma](https://github.com/louislam/uptime-kuma) with a **JSON Query** monitor type. This monitor periodically calls the Latest Location API and checks that fresh data is being received.

**Configuration steps:**

1. Add a new monitor in Uptime Kuma, select **JSON Query** as the monitor type.
2. Set the URL to your Reitti instance endpoint, including the API token:

   ```
   https://your-reitti-instance/api/v1/latest-location
   ```
   
3. Set the **Headers** field to:

   ```
   { "X-API-TOKEN": "your-api-token" }
   ``` 
   
4. In the **JSON Query Expression** field, enter the expression that calculates the age of the latest point in seconds:
   
   ```
   $floor(($toMillis($now()) - measurements.timestampMs)/1000
   ```
   
5. Set the **Condition** to **less than** and enter a value that defines your acceptable freshness window. For example, to alert if no fresh location data has arrived in the last 10 minutes:
   
  ```
   < 600
  ```

6. Set your expected check interval (e.g. every 5 minutes) and alerting preferences.

![Uptime Kuma JSON Query configuration](../img/uptime-kuma-check.png)

If no recent location data is available, the calculated age will exceed your threshold and Uptime Kuma will trigger an alert.

#### Prometheus JSON Exporter

Location tracking monitoring can be archived with [Prometheus](https://prometheus.io/) and [JSON Exporter](https://github.com/prometheus-community/json_exporter) as well.

`json.yml`:
```yaml
modules:
  reitti_location:
    metrics:
    - name: reitti_location_accuracy
      help: Location fix accuracy in meters
      valuetype: gauge
      path: "{.point.accuracyMeters}"
    - name: reitti_location_timestamp
      help: Unix timestamp of the last location fix in milliseconds
      valuetype: gauge
      path: "{.measurements.timestampMs}"
```

`prometheus.yml`:
```yaml
scrape_configs:
- job_name: reitti_location
  metrics_path: /probe
  params:
      module: [reitti_location]
  static_configs:
    - targets:
      - "https://your-reitti-instance/api/v1/latest-location?token=your-api-token"
      labels:
        user: 'optional-username'
  relabel_configs:
    - source_labels: [__address__]
      target_label: __param_target
    - target_label: __address__
      replacement: 127.0.0.1:7979
```

`alert.rules.yml`:
```yaml
groups:
- name: reitti.rules
  rules:
  - alert: ReittiLocationFixStale
    expr: (time() - reitti_location_timestamp / 1000) > 1800
    for: 1m
    labels:
      severity: warning
    annotations:
      summary: "Reitti location fix for {{ $labels.user }} is stale"
```

Warning: This will expose your API token on various [Prometheus endpoints](https://jfrog.com/blog/dont-let-prometheus-steal-your-fire/) and in the JSON Exporter log for `--log.level=info` and higher. Alternatively, one can move the token to the JSON module definition, limiting the module to one user:
```yaml
modules:
  reitti_location:
    headers:
      X-API-TOKEN: your-api-token
```

### What Can Be Achieved

- **Automated Monitoring**: Set up scripts that regularly check if your phone is sending location data
- **Smart Home Integration**: Use the response in Home Assistant to trigger automations when you're actively moving
- **Data Quality Assurance**: Ensure your location tracking is working consistently
- **Troubleshooting**: Quickly identify if there are issues with your mobile app or data flow