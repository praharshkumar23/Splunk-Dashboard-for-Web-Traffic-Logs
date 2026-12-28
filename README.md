# Web Traffic Monitoring Dashboard with Splunk

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3200&pause=900&color=2563EB&center=true&vCenter=true&width=760&lines=Apache+Access+Log+Analysis;Splunk+Dashboard+and+SPL;Web+Traffic+Investigation" alt="Animated project tagline" />
</p>

<p align="center">
  <img alt="Splunk" src="https://img.shields.io/badge/SIEM-Splunk-000000?logo=splunk" />
  <img alt="Source" src="https://img.shields.io/badge/Logs-Apache%20Access-blue" />
  <img alt="Sample" src="https://img.shields.io/badge/Sample-2%2C000%20events-2F855A" />
</p>

A Splunk dashboard project for exploring Apache access-log activity, including request volume, response codes, requested URIs and client IP distribution.

<p align="center">
  <img width="900" alt="Web Traffic Logs dashboard screenshot" src="https://github.com/user-attachments/assets/d5ed37e3-b921-4e53-8454-92b0cff3edff" />
</p>

## Dataset profile

The repository contains one file: [apache_logs.json](apache_logs.json).

| Measure | Observed value |
|---|---:|
| Records | 2,000 |
| Unique client IPs | 250 |
| HTTP methods | GET only |
| HTTP 200 responses | 1,168 |
| HTTP 3xx responses | 289 |
| HTTP 4xx responses | 376 |
| HTTP 5xx responses | 167 |

The sample spans approximately 66 minutes. It contains only GET requests, so it cannot be used to compare POST, PUT or other request-method behaviour.

## Quick start

1. Open Splunk Web → **Settings → Add Data → Upload**.
2. Upload `apache_logs.json`.
3. Set the source type to JSON and use an index such as `web_traffic_lab`.
4. Confirm fields are extracted: `ip`, `timestamp`, `method`, `uri`, `status`, `bytes` and `user_agent`.

Verification:

```spl
index=web_traffic_lab sourcetype=_json
| head 10
```

The index and sourcetype are examples; update them to match your Splunk configuration.

## Dashboard searches

### 1. Total requests by client IP

```spl
index=web_traffic_lab sourcetype=_json
| stats count AS requests by ip
| sort - requests
| head 10
```

### 2. HTTP response-code distribution

```spl
index=web_traffic_lab sourcetype=_json
| stats count by status
| sort status
```

### 3. Client-side errors (4xx)

```spl
index=web_traffic_lab sourcetype=_json
| where status>=400 AND status<500
| stats count AS client_errors by status
| sort - client_errors
```

### 4. Server-side errors (5xx)

```spl
index=web_traffic_lab sourcetype=_json
| where status>=500 AND status<600
| stats count AS server_errors by status
| sort - server_errors
```

### 5. Most requested URIs

```spl
index=web_traffic_lab sourcetype=_json
| stats count AS requests by uri
| sort - requests
| head 10
```

## Investigation workflow

1. Select a defined time range and confirm that the dataset is fully indexed.
2. Review request volume, response codes, client IPs and requested paths.
3. Identify patterns that differ from the sample baseline.
4. Pivot on relevant IPs or URIs and correlate with DNS, firewall, authentication or endpoint telemetry where available.
5. Record the evidence and distinguish a security lead from routine application behaviour.

A high number of 404 responses, a scripted User-Agent or repeated requests may be worth investigating, but none proves malicious activity on its own.

## Scope and limitations

- The repository contains one Apache-style JSON sample dataset and the README walkthrough.
- The data contains 2,000 GET requests and does not represent a live web server feed.
- The original README referenced additional mixed-access datasets that are not present in this repository snapshot. The searches above use only the committed `apache_logs.json`.
- A dashboard screenshot is included as a visual reference; the dashboard configuration/XML is not stored in this repository.
- No production alerting or automated response is configured.

## References

- [Splunk Search Reference](https://docs.splunk.com/Documentation/Splunk/latest/SearchReference/WhatsInThisManual)
- [Apache HTTP Server — Log Files](https://httpd.apache.org/docs/2.4/logs.html)

Maintained by [Praharsh Kumar](https://github.com/praharshkumar23) as a Splunk web-traffic analysis lab.
