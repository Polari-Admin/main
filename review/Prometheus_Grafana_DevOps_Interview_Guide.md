# Prometheus & Grafana — DevOps / System Administration Interview Guide

> Comprehensive interview preparation from Junior to Senior/Expert level. Focus: Linux and infrastructure monitoring, Prometheus architecture, exporters, PromQL, Alertmanager, Grafana, production operations, HA, troubleshooting, and enterprise scenarios.

## Table of Contents

1. Monitoring and Observability Fundamentals
2. Prometheus Architecture and Data Model
3. Installation and Service Operations
4. Prometheus Configuration and Scraping
5. Exporters and Infrastructure Monitoring
6. PromQL — Query Language
7. Recording Rules and Alerting Rules
8. Alertmanager
9. Grafana Architecture and Administration
10. Dashboards, Variables, and Visualization
11. Grafana Alerting and Notifications
12. Prometheus and Grafana Security
13. Storage, Retention, and Performance
14. High Availability, Federation, and Scaling
15. Kubernetes Monitoring
16. Linux and Enterprise Service Monitoring
17. Troubleshooting Runbooks
18. Backup, Upgrade, and Disaster Recovery
19. Advanced Topics
20. Production Scenarios
21. Best Practices and Operational Checklists
22. Essential Command Reference

---

## 1. Monitoring and Observability Fundamentals

### Q1. What is monitoring?
Monitoring is the continuous collection and analysis of system and application signals to understand availability, performance, capacity, and operational health. It helps operators detect failures, identify trends, and validate service-level objectives.

### Q2. What is observability?
Observability is the ability to infer the internal state of a system from its outputs. It commonly uses metrics, logs, and distributed traces, supported by context such as service topology and deployment metadata.

### Q3. What is the difference between monitoring and observability?
Monitoring commonly focuses on known failure modes and predefined signals. Observability supports investigation of unknown or complex behavior by correlating telemetry. They complement each other; observability does not replace operational monitoring and alerting.

### Q4. What are the three common telemetry pillars?
- Metrics: numeric time-series, useful for trends, rates, aggregation, and alerting.
- Logs: timestamped event records with detailed context.
- Traces: request paths across services and their timing/dependencies.

### Q5. What is a metric?
A metric is a measurement represented as a time-series with a name, labels, timestamp, and value. For example, `node_cpu_seconds_total` records cumulative CPU time.

### Q6. What is a time-series?
A time-series is a sequence of samples identified by a metric name and its complete label set. Every unique combination of metric name and labels creates a distinct series.

### Q7. What is cardinality?
Cardinality is the number of unique time-series. Labels such as user IDs, request IDs, full URLs, or unbounded client IPs can create very high cardinality and increase memory, CPU, and storage costs.

### Q8. What is the difference between availability and performance monitoring?
Availability monitoring asks whether a service is reachable and functioning. Performance monitoring measures latency, throughput, saturation, resource use, and error rates. A service can be available but too slow to be useful.

### Q9. What are the four golden signals?
- Latency: time required to serve requests.
- Traffic: demand or request volume.
- Errors: failed requests or operations.
- Saturation: how close a resource is to its capacity limit.

### Q10. What are USE and RED methods?
- USE: Utilization, Saturation, Errors — often useful for infrastructure resources.
- RED: Rate, Errors, Duration — often useful for request-driven services.

### Q11. What is an SLI?
A Service Level Indicator is a measurable signal of service behavior, such as successful request ratio or latency below a threshold.

### Q12. What is an SLO?
A Service Level Objective is a target for an SLI over a defined period, such as 99.9% successful requests over 30 days.

### Q13. What is an SLA?
A Service Level Agreement is a formal agreement with users or customers, often including service commitments and consequences. An SLO is an internal or external reliability target; an SLA is contractual.

### Q14. What is an error budget?
The permitted unreliability implied by an SLO. For a 99.9% availability target, the error budget is 0.1% of the applicable measurement window.

### Q15. What makes a good alert?
A good alert is actionable, indicates user or service impact, has a clear owner and runbook, avoids unnecessary noise, and fires early enough for an operator to respond.

### Q16. What is alert fatigue?
Alert fatigue occurs when excessive, low-value, duplicate, or non-actionable alerts cause operators to ignore notifications. Reduce it with symptom-based alerts, grouping, inhibition, sensible thresholds, and ownership.

### Q17. What is black-box monitoring?
It checks a service from an external user perspective, such as HTTP availability, DNS resolution, TLS validity, or synthetic transactions.

### Q18. What is white-box monitoring?
It observes internal telemetry such as process metrics, queue depth, database connections, application counters, and runtime statistics.

### Q19. What is pull vs push monitoring?
Prometheus primarily uses a pull model: it scrapes targets. Push can be useful for short-lived batch jobs via Pushgateway, but it should not be used as a general replacement for scraping long-running services.

### Q20. Why is Prometheus popular in infrastructure monitoring?
It offers a dimensional time-series model, a powerful query language, service discovery, a simple pull-based architecture, exporters, alerting integration, and a broad cloud-native ecosystem.

## 2. Prometheus Architecture and Data Model

### Q21. Explain Prometheus architecture.
Main components:
- Prometheus server: scrapes targets, evaluates rules, and stores time-series locally.
- Exporters: expose metrics for systems that do not natively expose Prometheus metrics.
- Instrumented applications: expose metrics directly.
- Alertmanager: groups, deduplicates, routes, silences, and inhibits alerts.
- PromQL: queries and aggregates time-series.
- Grafana: visualizes Prometheus and other data sources.
- Service discovery: finds targets dynamically.

### Q22. What is a Prometheus target?
A target is an endpoint that Prometheus scrapes, typically exposing metrics at `/metrics`.

### Q23. What is a scrape?
A scrape is an HTTP request made by Prometheus to retrieve metrics from a target at a configured interval.

### Q24. What is a scrape job?
A scrape job is a group of targets and scrape configuration sharing common settings such as metrics path, scheme, interval, and labels.

### Q25. What is the default metrics path?
The common default is `/metrics`, but the path can be changed with `metrics_path`.

### Q26. What is the Prometheus exposition format?
It is a text-based format in which metrics are exposed as metric names, optional labels, values, and optional timestamps, with metadata such as HELP and TYPE lines.

Example:
```text
# HELP http_requests_total Total HTTP requests
# TYPE http_requests_total counter
http_requests_total{method="GET",code="200"} 1234
```

### Q27. What is a label?
A label is a key/value dimension attached to a metric, such as `instance="10.0.0.10:9100"` or `job="node"`.

### Q28. Why should label values be bounded?
Every unique label combination creates another time-series. Unbounded labels can cause cardinality explosions, high memory usage, slow queries, and excessive disk usage.

### Q29. What is the `up` metric?
`up` is generated by Prometheus for each scrape target. It is `1` when the last scrape succeeded and `0` when it failed.

```promql
up
up{job="node"}
```

### Q30. What is `scrape_duration_seconds`?
It measures how long a scrape took. Long scrape durations can indicate slow exporters, overloaded targets, large metric payloads, or network issues.

### Q31. What is `scrape_samples_scraped`?
It indicates the number of samples scraped from a target. Sudden increases can reveal exporter changes or cardinality growth.

### Q32. What is `scrape_samples_post_metric_relabeling`?
It reports the number of samples remaining after metric relabeling. A large difference from scraped samples may indicate that relabeling rules drop many metrics.

### Q33. What is a counter?
A counter is a monotonically increasing value that can reset when the process restarts. Examples include total requests and total errors. Use `rate()` or `increase()` to analyze counter changes.

### Q34. What is a gauge?
A gauge can increase or decrease. Examples include current memory usage, active connections, queue depth, and temperature.

### Q35. What is a histogram?
A histogram samples observations into configurable buckets and exposes bucket counts, sum, and count. It supports calculating approximate quantiles with `histogram_quantile()`.

### Q36. What is a summary?
A summary calculates streaming quantiles in the instrumented application and exposes quantile values, sum, and count. Quantiles from summaries generally cannot be aggregated across instances in the same way histogram buckets can.

### Q37. Counter vs gauge?
A counter tracks cumulative events; a gauge tracks a value that can move up or down. Applying `rate()` to a gauge is generally incorrect.

### Q38. Histogram vs summary?
Histograms expose bucket counts that can be aggregated across instances and queried for quantiles. Summary quantiles are calculated client-side and are generally not aggregatable across replicas. Histograms are often preferred for fleet-wide latency analysis.

### Q39. What is a metric name convention?
Use clear, stable names and unit/type suffixes where appropriate, such as `_total` for counters and `_seconds` for seconds. Follow Prometheus naming recommendations and avoid ambiguous units.

### Q40. What is the TSDB?
The Time Series Database is Prometheus's storage engine for time-series samples, including in-memory head data and persisted blocks.

## 3. Installation and Service Operations

### Q41. How do you install Prometheus on Linux?
Use the approved package or official release artifact, verify its checksum/signature, create a dedicated service account, configure directories and systemd, and restrict network access. In enterprise environments, use an internal artifact repository when internet access is restricted.

### Q42. Why run Prometheus as a dedicated user?
It limits filesystem and host privileges. Prometheus generally does not need root privileges to scrape targets and serve its UI/API on a configured port.

### Q43. What directories should be planned?
Common examples:
- Binary: `/usr/local/bin/prometheus`
- Configuration: `/etc/prometheus/`
- Rules: `/etc/prometheus/rules/`
- Data: `/var/lib/prometheus/`
- Console templates: optional console directories.

Paths vary by packaging and local standards.

### Q44. What is a typical Prometheus systemd service?
```ini
[Unit]
Description=Prometheus Monitoring
Wants=network-online.target
After=network-online.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/prometheus \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus \
  --storage.tsdb.retention.time=15d \
  --web.listen-address=127.0.0.1:9090
Restart=on-failure
RestartSec=5
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```
Bind to `127.0.0.1` only when a local reverse proxy or secure tunnel is intended. Otherwise use a protected management interface and firewall rules.

### Q45. How do you enable and check Prometheus?
```bash
systemctl daemon-reload
systemctl enable --now prometheus
systemctl status prometheus
journalctl -u prometheus -f
```

### Q46. How do you validate Prometheus configuration?
```bash
promtool check config /etc/prometheus/prometheus.yml
```
Also validate rule files:
```bash
promtool check rules /etc/prometheus/rules/*.yml
```

### Q47. How do you reload Prometheus configuration?
When lifecycle reload is enabled, send SIGHUP or call the reload endpoint if enabled and appropriately protected:
```bash
kill -HUP "$(pidof prometheus)"
```
A reload can also be triggered through the supported HTTP reload endpoint when `--web.enable-lifecycle` is enabled. Protect that endpoint; it can change runtime configuration.

### Q48. How do you check the Prometheus version?
```bash
prometheus --version
promtool --version
```

### Q49. Which ports are commonly used?
Prometheus commonly listens on TCP 9090. Exporter ports vary: Node Exporter commonly 9100, Blackbox Exporter 9115, and other exporters have their own ports. Alertmanager commonly listens on 9093. Restrict access to trusted networks.

### Q50. What should be checked before production installation?
OS/kernel support, CPU/RAM, disk capacity and IOPS, retention, scrape interval, target count, cardinality, network/firewall, TLS/authentication, backup, HA, monitoring of Prometheus itself, and operational ownership.

## 4. Prometheus Configuration and Scraping

### Q51. What is `prometheus.yml`?
The main Prometheus configuration file. It defines global settings, rule files, scrape jobs, service discovery, relabeling, and Alertmanager targets.

### Q52. Explain a basic Prometheus configuration.
```yaml
global:
  scrape_interval: 30s
  evaluation_interval: 30s
  external_labels:
    environment: production
    region: lon

rule_files:
  - /etc/prometheus/rules/*.yml

alerting:
  alertmanagers:
    - static_configs:
        - targets:
            - alertmanager.example.com:9093

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets:
          - localhost:9090

  - job_name: node
    scrape_interval: 15s
    static_configs:
      - targets:
          - node01.example.com:9100
          - node02.example.com:9100
```

### Q53. What is `scrape_interval`?
The interval between scrape attempts for a job or globally. Shorter intervals improve detection granularity but increase load, storage, and network traffic.

### Q54. What is `evaluation_interval`?
The interval at which Prometheus evaluates recording and alerting rules.

### Q55. What is `scrape_timeout`?
The maximum time allowed for a scrape. It must not exceed the scrape interval. A target that regularly approaches the timeout may be overloaded or exposing too many/slow metrics.

### Q56. What is static service discovery?
Targets are explicitly listed in the configuration. It is simple for small, stable environments but harder to maintain at scale.

### Q57. What is dynamic service discovery?
Prometheus discovers targets through integrations such as Kubernetes, Consul, cloud APIs, or file-based discovery. It reduces manual target maintenance.

### Q58. What is file-based service discovery?
Prometheus reads target groups from JSON or YAML files and can detect updates without restarting the server.

Example:
```yaml
scrape_configs:
  - job_name: node
    file_sd_configs:
      - files:
          - /etc/prometheus/file_sd/*.yml
        refresh_interval: 30s
```

### Q59. What is relabeling?
Relabeling modifies or filters target labels before scraping. It can select targets, rewrite labels, or construct labels from discovered metadata.

### Q60. What is metric relabeling?
`metric_relabel_configs` runs on samples after scraping but before ingestion. It can drop or modify metrics and labels. It does not prevent the exporter from generating or transmitting those samples.

### Q61. What is the difference between `relabel_configs` and `metric_relabel_configs`?
Target relabeling operates on target metadata before scraping. Metric relabeling operates on individual scraped samples before ingestion.

### Q62. How do you drop a noisy metric?
Example:
```yaml
metric_relabel_configs:
  - source_labels: [__name__]
    regex: 'unneeded_metric_.*'
    action: drop
```
Use this only after checking dashboard, alert, and recording-rule dependencies.

### Q63. What is `honor_labels`?
It controls how Prometheus handles label conflicts between labels exposed by a target and labels added by Prometheus. The default behavior generally protects server-side target labels by renaming conflicting scraped labels.

### Q64. What is `external_labels`?
Labels attached to time-series and alerts when communicating with external systems. They can identify cluster, region, environment, or Prometheus replica.

### Q65. What is `sample_limit`?
A per-scrape limit on samples accepted from a target. It can protect against unexpectedly large scrapes but may cause scrape failures if exceeded.

### Q66. What is `target_limit`?
A limit on the number of targets accepted for a scrape job, supported by relevant Prometheus versions. It helps protect against accidental discovery explosions.

### Q67. How do you secure scrape endpoints?
Use network segmentation, firewall rules, TLS, authentication where supported, and secure service discovery. Avoid exposing exporter endpoints to untrusted networks.

### Q68. How do you monitor scrape failures?
```promql
up == 0
```
Also monitor scrape duration, sample count, target count, and Prometheus rule evaluation failures.

### Q69. What is a scrape pool?
An internal grouping of targets and scrape configuration for a job. It is useful to understand when diagnosing job-level scrape behavior.

### Q70. What happens if an exporter is down?
Prometheus marks the target's `up` metric as 0 for failed scrapes. Historical samples remain available until retention expires, but new exporter metrics are not collected during the outage.

## 5. Exporters and Infrastructure Monitoring

### Q71. What is an exporter?
An exporter translates metrics from a system or service into Prometheus exposition format. It typically exposes an HTTP `/metrics` endpoint.

### Q72. What is Node Exporter?
Node Exporter exposes Linux host metrics such as CPU, memory, filesystem, network, load, and selected kernel statistics.

### Q73. Which port does Node Exporter commonly use?
TCP 9100 by default.

### Q74. What are important Node Exporter metrics?
Examples:
- `node_cpu_seconds_total`
- `node_memory_MemAvailable_bytes`
- `node_memory_MemTotal_bytes`
- `node_filesystem_avail_bytes`
- `node_filesystem_size_bytes`
- `node_network_receive_bytes_total`
- `node_network_transmit_bytes_total`
- `node_load1`, `node_load5`, `node_load15`
- `node_disk_read_bytes_total`
- `node_disk_written_bytes_total`

Metric availability depends on enabled collectors and exporter version.

### Q75. How do you calculate Linux memory utilization?
```promql
100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)
```
Use `MemAvailable` rather than simply subtracting free memory; Linux uses memory for cache and buffers.

### Q76. How do you calculate filesystem utilization?
```promql
100 * (1 -
  node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"}
  /
  node_filesystem_size_bytes{fstype!~"tmpfs|overlay"}
)
```
Filter pseudo filesystems and mount points appropriate to the environment.

### Q77. How do you calculate CPU utilization?
A common host-level approximation over five minutes:
```promql
100 * (1 - avg by (instance) (
  rate(node_cpu_seconds_total{mode="idle"}[5m])
))
```
For more accurate interpretation, consider CPU modes, guest time, and whether the metric set includes all relevant cores.

### Q78. How do you calculate network throughput?
```promql
rate(node_network_receive_bytes_total[5m]) * 8
rate(node_network_transmit_bytes_total[5m]) * 8
```
The result is bits per second. Filter loopback and virtual interfaces as appropriate.

### Q79. What is Blackbox Exporter?
It probes endpoints from an external perspective, supporting modules such as HTTP, HTTPS, DNS, TCP, and ICMP. It is useful for availability and synthetic checks.

### Q80. What are important Blackbox Exporter metrics?
Examples include:
- `probe_success`
- `probe_duration_seconds`
- `probe_http_status_code`
- `probe_ssl_earliest_cert_expiry`
- `probe_dns_lookup_time_seconds`

### Q81. How do you monitor TLS certificate expiry?
Using Blackbox Exporter:
```promql
(probe_ssl_earliest_cert_expiry - time()) / 86400
```
This returns days until expiry for successful probes where the metric is available.

### Q82. What is process exporter?
It exposes process-level metrics, allowing monitoring of process counts and resource usage. Use carefully because process matching and labels can create cardinality.

### Q83. How do you monitor MySQL?
Use a MySQL exporter with a dedicated least-privilege monitoring account. Monitor availability, connections, query/transaction rates, replication status/lag, buffer pool, locks, and slow-query indicators.

### Q84. How do you monitor PostgreSQL?
Use a PostgreSQL exporter with a monitoring role. Monitor connections, transactions, locks, replication lag, checkpoints, cache behavior, deadlocks, and database growth.

### Q85. How do you monitor Redis?
Use Redis Exporter. Monitor availability, connected clients, memory, evictions, keyspace, commands, replication, persistence status, and latency indicators.

### Q86. How do you monitor RabbitMQ?
Use RabbitMQ's Prometheus plugin or supported exporter. Monitor node health, queues, ready/unacknowledged messages, consumers, publish/deliver rates, connections, channels, memory, and disk alarms.

### Q87. How do you monitor Kafka?
Use supported Kafka metrics/JMX exporter or an integration. Monitor broker availability, request latency, under-replicated partitions, offline partitions, ISR changes, consumer lag, disk, network, and controller health.

### Q88. How do you monitor MinIO?
Use MinIO's supported Prometheus metrics endpoints and authentication model for the installed version. Monitor cluster/node health, capacity, drives, requests, errors, latency, healing, and replication. Verify the exact metrics endpoint and version documentation; endpoints can differ across releases.

### Q89. How do you monitor HAProxy or NGINX?
Use the native status/metrics endpoint or a supported exporter. Monitor connections, requests, response codes, backend health, queueing, latency, and upstream errors.

### Q90. What is the difference between exporter and application instrumentation?
An exporter collects or translates metrics from an external system. Application instrumentation adds metrics directly to application code through a Prometheus client library or OpenTelemetry SDK.

## 6. PromQL — Query Language

### Q91. What is PromQL?
PromQL is Prometheus's functional query language for selecting, filtering, aggregating, and calculating values from time-series data.

### Q92. What is an instant vector?
A set of time-series each containing one sample at a single evaluation timestamp.

### Q93. What is a range vector?
A set of time-series containing a range of samples over a specified time window, such as `[5m]`.

### Q94. What is a scalar?
A single numeric floating-point value.

### Q95. What is a string in PromQL?
A string literal. PromQL has limited string handling compared with general-purpose programming languages.

### Q96. How do you select all series for a metric?
```promql
node_memory_MemAvailable_bytes
```

### Q97. How do you filter by label?
```promql
up{job="node"}
```

### Q98. Explain label matchers.
- `=` exact match.
- `!=` not equal.
- `=~` regular-expression match.
- `!~` regex non-match.

Example:
```promql
up{environment=~"prod|uat", job!="test"}
```

### Q99. What is `rate()`?
It calculates the per-second average increase of a counter over a range, adjusting for counter resets. Apply it to counters, not gauges.

```promql
rate(http_requests_total[5m])
```

### Q100. What is `irate()`?
It calculates an instant per-second rate using the last two samples in the range. It is more sensitive to short-term changes and can be noisy; `rate()` is usually preferred for alerts.

### Q101. What is `increase()`?
It estimates the total counter increase over a specified range:
```promql
increase(http_requests_total[1h])
```

### Q102. Why apply `rate()` before aggregation?
Counter resets must be detected per original time-series. Correct pattern:
```promql
sum by (job) (rate(http_requests_total[5m]))
```
Aggregating counters first can hide individual resets.

### Q103. What does `sum by()` do?
It sums series while retaining only the specified grouping labels:
```promql
sum by (instance) (rate(node_network_receive_bytes_total[5m]))
```

### Q104. What does `without()` do?
It aggregates while retaining all labels except the listed ones:
```promql
sum without (cpu, mode) (rate(node_cpu_seconds_total[5m]))
```

### Q105. What does `avg by()` do?
It calculates the average across series for each grouping label set.

### Q106. What is `count()`?
It counts the number of input series or elements in the vector:
```promql
count(up == 1)
```

### Q107. What is `topk()`?
It returns the top K series by sample value:
```promql
topk(5, rate(http_requests_total[5m]))
```

### Q108. What is `bottomk()`?
It returns the bottom K series by value.

### Q109. What is `max_over_time()`?
It returns the maximum sample value for each series over a range:
```promql
max_over_time(node_memory_MemAvailable_bytes[1h])
```

### Q110. What is `avg_over_time()`?
It calculates the average of samples in a range for each series.

### Q111. What is `histogram_quantile()`?
It estimates a quantile from histogram bucket rates. Example p95 latency:
```promql
histogram_quantile(
  0.95,
  sum by (le, job) (rate(http_request_duration_seconds_bucket[5m]))
)
```
The `le` bucket label must be retained through aggregation.

### Q112. How do you calculate HTTP error percentage?
Example for a metric with `code` labels:
```promql
100 *
sum(rate(http_requests_total{code=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
```
Handle the no-traffic case and ensure numerator/denominator represent the same request population.

### Q113. How do you calculate request rate per service?
```promql
sum by (service) (rate(http_requests_total[5m]))
```

### Q114. How do you calculate average request duration from histogram sum/count?
```promql
sum by (service) (rate(http_request_duration_seconds_sum[5m]))
/
sum by (service) (rate(http_request_duration_seconds_count[5m]))
```

### Q115. How do you calculate p99 latency?
```promql
histogram_quantile(
  0.99,
  sum by (le, service) (rate(http_request_duration_seconds_bucket[5m]))
)
```

### Q116. How do you detect targets down?
```promql
up == 0
```
Use `for:` in an alert rule to avoid alerting on brief transient failures.

### Q117. How do you find targets that disappeared from service discovery?
A missing target does not necessarily produce `up == 0`, because the target may no longer exist in the scrape pool. Compare expected inventory/service-discovery metrics with discovered targets, or use an external inventory signal.

### Q118. What is vector matching?
It defines how PromQL combines series from two vectors using matching labels, such as `on()` or `ignoring()`, and cardinality modifiers like `group_left` and `group_right`.

### Q119. What does `on()` do?
It specifies the labels used to match series between vectors:
```promql
a / on(instance) b
```

### Q120. What does `ignoring()` do?
It matches vectors while ignoring specified labels:
```promql
a / ignoring(code) b
```

### Q121. What are `group_left` and `group_right`?
They allow many-to-one or one-to-many vector matching when the relationship is valid. Use carefully and understand the label propagation rules.

### Q122. What does `absent()` do?
It returns a result when the input vector has no series:
```promql
absent(up{job="critical-api"})
```
It is useful for detecting missing expected metrics, but labels and expected target inventory must be designed correctly.

### Q123. What does `changes()` do?
It counts how many times a time-series value changed within a range.

### Q124. What does `resets()` do?
It counts counter resets within a range:
```promql
resets(process_start_time_seconds[1d])
```
Use it with suitable counter metrics; process start time is a gauge-like timestamp and can be used to detect restarts by change.

### Q125. What is the `offset` modifier?
It evaluates a selector relative to an earlier time:
```promql
rate(http_requests_total[5m] offset 1d)
```
Useful for comparing current behavior with a previous period.

### Q126. What is a subquery?
A subquery evaluates an expression over a range at a specified resolution:
```promql
max_over_time(
  (rate(http_requests_total[5m]))[1h:1m]
)
```

### Q127. How do you avoid expensive PromQL?
Select only needed metrics, filter labels early, use appropriate ranges, avoid unbounded high-cardinality queries, use recording rules for repeated expensive expressions, and inspect query execution time.

### Q128. What is the difference between `rate` and `delta`?
`rate()` is intended for counters and handles resets. `delta()` calculates the difference between first and last samples for gauges and does not provide counter-reset handling.

### Q129. Why can a ratio query return no data?
Possible reasons include missing series, mismatched labels, no traffic, scrape failure, label mismatch in vector matching, or filters that exclude all samples. Use `or`, `absent`, or explicit inventory signals only when semantics are clear.

### Q130. How do you compare current and previous day traffic?
```promql
sum(rate(http_requests_total[5m]))
/
sum(rate(http_requests_total[5m] offset 1d))
```
Interpret carefully around daily traffic patterns and zero denominators.

## 7. Recording Rules and Alerting Rules

### Q131. What is a recording rule?
A recording rule precomputes a PromQL expression and stores the result as a new time-series. It reduces repeated query cost and can standardize common calculations.

### Q132. What is an alerting rule?
An alerting rule evaluates a PromQL expression and creates an alert when the expression returns active results.

### Q133. What is a `for` clause?
It requires the alert condition to remain true for a specified duration before the alert becomes firing. It helps reduce transient/noisy alerts.

### Q134. What is a `keep_firing_for` clause?
In supported Prometheus versions, it can keep an alert firing for a configured period after the expression stops matching, reducing rapid state flapping. Verify version support.

### Q135. Example recording rule.
```yaml
groups:
  - name: node-recording-rules
    interval: 30s
    rules:
      - record: instance:node_cpu_utilisation:rate5m
        expr: |
          1 - avg by (instance) (
            rate(node_cpu_seconds_total{mode="idle"}[5m])
          )
```

### Q136. Example alert for a down target.
```yaml
groups:
  - name: infrastructure-alerts
    rules:
      - alert: TargetDown
        expr: up == 0
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Target {{ $labels.instance }} is down"
          description: "Prometheus has failed to scrape job {{ $labels.job }} for more than five minutes."
```

### Q137. Example high memory alert.
```yaml
- alert: HostMemoryHigh
  expr: |
    100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) > 90
  for: 10m
  labels:
    severity: warning
  annotations:
    summary: "High memory utilization on {{ $labels.instance }}"
```
Thresholds should be based on workload behavior and available memory headroom, not copied blindly.

### Q138. Example filesystem alert.
```yaml
- alert: HostFilesystemAlmostFull
  expr: |
    100 * (1 -
      node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"}
      /
      node_filesystem_size_bytes{fstype!~"tmpfs|overlay"}
    ) > 90
  for: 10m
  labels:
    severity: warning
```
Add exclusions for expected mounts and consider both percentage and absolute free space.

### Q139. What is alert state pending?
The expression is true but the `for` duration has not elapsed.

### Q140. What is alert state firing?
The expression has remained true for the required duration and the alert is active.

### Q141. What is alert state inactive?
The expression is not currently producing an active alert instance.

### Q142. How do you test alert rules?
```bash
promtool check rules /etc/prometheus/rules/*.yml
promtool test rules /etc/prometheus/tests/*.yml
```
Use rule unit tests with controlled input series and expected alert/recording outputs.

### Q143. What should alert annotations contain?
A concise summary, impact/context, useful labels, dashboard/runbook links, and a clear next action. Do not put sensitive data into alert labels or notifications.

## 8. Alertmanager

### Q144. What is Alertmanager?
Alertmanager receives alerts from Prometheus and handles grouping, deduplication, routing, silencing, inhibition, and notification delivery.

### Q145. Prometheus alerting vs Alertmanager?
Prometheus evaluates alert rules and sends alert events. Alertmanager manages notification policy and delivery.

### Q146. What is alert grouping?
Grouping combines related alerts into one notification, reducing notification storms. Group by labels that represent the incident boundary, such as alert name, cluster, and service.

### Q147. What is deduplication?
It suppresses repeated notifications for the same alert group while the alert remains active, according to Alertmanager timing and state.

### Q148. What is inhibition?
Inhibition suppresses lower-level alerts when a related higher-level alert is firing. Example: suppress per-service endpoint alerts when the entire cluster is unreachable.

### Q149. What is a silence?
A silence temporarily mutes alerts matching specified label matchers for a defined time window, with a reason and creator.

### Q150. What is routing?
Routing determines which receiver receives an alert based on labels and route configuration.

### Q151. What is a receiver?
A receiver defines one or more notification integrations, such as email, webhook, PagerDuty, Slack-compatible endpoints, or other supported integrations.

### Q152. What are `group_wait`, `group_interval`, and `repeat_interval`?
- `group_wait`: wait before sending the first notification for a new group.
- `group_interval`: minimum interval between notifications for an updated group.
- `repeat_interval`: interval before repeating an unchanged firing notification.

### Q153. Example Alertmanager configuration.
```yaml
global:
  resolve_timeout: 5m

route:
  receiver: default-email
  group_by: [alertname, cluster, service]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  routes:
    - matchers:
        - severity="critical"
      receiver: oncall
      continue: false

receivers:
  - name: default-email
    email_configs:
      - to: 'ops@example.com'
        from: 'alertmanager@example.com'
        smarthost: 'smtp.example.com:587'
        auth_username: 'alertmanager@example.com'
        auth_password_file: /etc/alertmanager/smtp-password

  - name: oncall
    webhook_configs:
      - url: 'https://incident.example.com/prometheus'
        send_resolved: true
```
Protect credentials and validate the configuration with the matching Alertmanager binary.

### Q154. How do you validate Alertmanager configuration?
```bash
amtool check-config /etc/alertmanager/alertmanager.yml
```

### Q155. How do you silence an alert?
Use the Alertmanager UI or `amtool` with exact matchers, start/end time, and a meaningful comment/creator. Avoid broad silences that hide unrelated incidents.

### Q156. How do you troubleshoot notifications not arriving?
Check alert state in Prometheus, Prometheus-to-Alertmanager connectivity, Alertmanager route matching, receiver configuration, integration credentials, DNS/TLS/firewall, notification logs, and receiver-side rejection.

### Q157. What is HA Alertmanager?
Multiple Alertmanager instances can run in a cluster and coordinate alert notification state. Prometheus should be configured to send alerts to all intended Alertmanager peers/endpoints, not only a single instance.

### Q158. Does Alertmanager HA require a load balancer?
Prometheus can be configured with multiple Alertmanager targets. A load balancer may be used for UI/API access, but alert delivery architecture should follow the documented HA model and avoid routing all alert traffic to only one instance.

## 9. Grafana Architecture and Administration

### Q159. What is Grafana?
Grafana is an observability and visualization platform used to query, explore, alert on, and visualize metrics, logs, and traces from supported data sources.

### Q160. Does Grafana store Prometheus metrics?
Normally no. Prometheus stores its own time-series data; Grafana queries Prometheus and stores its own configuration, dashboards, users, and metadata in its database.

### Q161. What are Grafana data sources?
Connections to systems such as Prometheus, Loki, Elasticsearch/OpenSearch, InfluxDB, PostgreSQL, and other supported backends.

### Q162. What is a Grafana dashboard?
A collection of panels, variables, annotations, and layout settings that present data for a particular operational purpose.

### Q163. What is a panel?
A visualization or data display component, such as a time-series graph, stat, table, gauge, heatmap, or logs panel.

### Q164. What is a Grafana organization?
An organizational boundary for users, dashboards, folders, and data sources in Grafana's multi-organization model. Many enterprises instead use teams and folders within a primary organization.

### Q165. What are Grafana users, teams, and roles?
Users authenticate to Grafana; teams group users; roles and permissions determine access to dashboards, folders, data sources, and administrative functions. Exact capabilities depend on Grafana edition/version.

### Q166. What is the Grafana database?
It stores Grafana application state, such as users, organizations, dashboards, data source definitions, alert configuration, and preferences. SQLite is common for simple/single-node installations; PostgreSQL or MySQL-compatible databases may be used for production deployments depending on version/support.

### Q167. How do you install Grafana on Linux?
Use the vendor-supported package/repository or approved internal mirror, verify packages, configure the service, data directory, database, authentication, TLS/reverse proxy, and firewall. Follow the version-specific upgrade path.

### Q168. Which port does Grafana commonly use?
TCP 3000 by default. In production, expose it through a protected reverse proxy or ingress with TLS and authentication.

### Q169. How do you check Grafana service status?
```bash
systemctl status grafana-server
journalctl -u grafana-server -f
```

### Q170. Where is Grafana configuration?
Common Linux package path is `/etc/grafana/grafana.ini`; provisioning files are commonly under `/etc/grafana/provisioning/`. Paths vary by installation method.

### Q171. How do you change Grafana's HTTP port?
Set the appropriate `http_port` in the server configuration, restart Grafana, and update firewall/reverse-proxy settings.

### Q172. How do you configure a reverse proxy?
Configure Grafana's root URL and serve it behind a correctly configured proxy. If hosted under a subpath, align `root_url` and `serve_from_sub_path` with the proxy rewrite behavior.

### Q173. What is Grafana provisioning?
Provisioning allows data sources, dashboards, alerting resources, and other supported configuration to be managed from files at startup or through supported provisioning mechanisms. It helps make configuration repeatable and version-controlled.

### Q174. How do you provision a Prometheus data source?
Example file:
```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus.example.com:9090
    isDefault: true
    editable: false
```
Place it in the configured provisioning directory and restart/reload according to the deployment method.

### Q175. How do you provision dashboards?
Use a dashboard provider YAML file pointing to a directory of dashboard JSON files. Keep dashboard JSON in version control and control ownership/updates through provisioning.

### Q176. What is the difference between dashboard provisioning and dashboard import?
Import is commonly a UI/API action to load a dashboard. Provisioning manages dashboard definitions declaratively from files and is better suited to repeatable enterprise configuration.

### Q177. How do you back up Grafana?
Back up the Grafana database using database-consistent procedures, provisioning files, dashboard JSON if maintained externally, plugins and configuration as needed, and secrets through an approved secure process.

### Q178. What is a Grafana plugin?
An extension that adds data sources, panels, or application functionality. Use trusted plugins, pin/track versions, and review compatibility and security.

### Q179. How do you upgrade Grafana?
Review release notes and compatibility, back up the database/configuration, test plugins and dashboards, upgrade in a maintenance window, validate data sources and alerting, and keep a rollback plan.

## 10. Dashboards, Variables, and Visualization

### Q180. What makes a good infrastructure dashboard?
It should answer operational questions quickly: overall health, capacity, saturation, trends, top offenders, and drill-down paths. Use consistent units, meaningful thresholds, clear labels, and avoid excessive panels.

### Q181. What is a Grafana variable?
A variable is a reusable selection or query result used to parameterize dashboards, such as cluster, environment, namespace, job, or instance.

### Q182. What is a query variable?
A variable whose options are generated by querying a data source, for example label values from Prometheus.

### Q183. What is a dashboard time range?
The time window used by dashboard panels. It can be relative (last 1 hour) or absolute. Panel query resolution and data availability affect the displayed result.

### Q184. What is a dashboard refresh interval?
How often Grafana refreshes panel queries. Very frequent refreshes can increase query load and should be aligned with scrape interval and operational needs.

### Q185. What is a panel transformation?
A Grafana-side operation that modifies query results for presentation, such as joining, filtering, renaming, or calculating fields. Prefer backend queries for heavy aggregation when possible.

### Q186. What are annotations?
Events overlaid on dashboard time-series, such as deployments, incidents, maintenance windows, or configuration changes.

### Q187. What is a dashboard folder?
A way to organize dashboards and apply permissions to groups of dashboards.

### Q188. How should dashboard permissions be managed?
Use folders, teams, and least-privilege roles. Avoid sharing administrator credentials and review permissions for sensitive infrastructure or tenant data.

### Q189. How do you make dashboards portable?
Use provisioning, dashboard JSON in version control, variables for environment/cluster selection, stable data source UIDs, and avoid hardcoded hostnames or credentials.

### Q190. What is a data source UID?
A stable identifier for a Grafana data source, useful for dashboard references and provisioning. It allows dashboards to refer to a data source consistently across environments.

### Q191. Why can a dashboard show “No data”?
Possible causes include data source connectivity, wrong time range, incorrect metric/labels, scrape failure, query syntax, variable expansion, permissions, or retention gaps. Test the query in Explore and Prometheus UI.

### Q192. Why is a Grafana graph different from the Prometheus graph?
Grafana may use different query step/resolution, time range, transformations, variables, or panel settings. Compare the exact query, start/end timestamps, step, and returned labels.

## 11. Grafana Alerting and Notifications

### Q193. What is Grafana Alerting?
Grafana Alerting evaluates alert rules and routes notifications. It can query one or more data sources and use contact points and notification policies.

### Q194. Grafana alerting vs Prometheus alerting?
Prometheus rules are evaluated by Prometheus and notifications are managed by Alertmanager. Grafana-managed alert rules are evaluated by Grafana and use Grafana's notification policy system. Data-source-managed alert rules may be managed by the backend. Avoid duplicating the same alert in multiple systems without a clear ownership model.

### Q195. What is a contact point?
A destination/integration used to send notifications, such as email, webhook, or supported incident/chat systems.

### Q196. What is a notification policy?
A routing tree that matches alert labels and determines which contact point receives notifications, including grouping and timing behavior.

### Q197. What is an alert rule evaluation group?
A group of Grafana alert rules evaluated on a shared schedule, depending on the alerting configuration.

### Q198. What is alert state `NoData`?
The query returned no data. It is not necessarily the same as healthy; configure how no-data and execution errors should be handled.

### Q199. What is alert state `Error`?
The alert query or evaluation failed. Treat it as a monitoring-system problem and alert on monitoring pipeline health.

### Q200. How do you avoid duplicate notifications?
Define a clear alert ownership model, avoid duplicate rules in Prometheus and Grafana, group alerts, use stable labels, and coordinate routing between Alertmanager and Grafana notification policies.

## 12. Prometheus and Grafana Security

### Q201. Should Prometheus be publicly exposed?
Generally no. Prometheus provides powerful query and operational endpoints and may expose sensitive infrastructure metadata. Restrict access using network controls, authentication, TLS, and a secure reverse proxy.

### Q202. Does Prometheus provide built-in authentication?
Prometheus supports web configuration for TLS and basic authentication in supported versions, but enterprise deployments commonly place it behind a secured proxy or identity-aware access layer. Verify the version-specific security documentation.

### Q203. How do you secure exporters?
Bind to the required interface, restrict access to Prometheus scrape sources, use TLS/authentication where supported, patch regularly, and avoid exposing debug/admin endpoints.

### Q204. How do you secure Grafana?
- Enforce TLS.
- Integrate with enterprise SSO where available.
- Disable or tightly control anonymous access.
- Restrict administrator privileges.
- Use least-privilege folder/data-source permissions.
- Protect service account tokens and API keys.
- Patch Grafana and plugins.
- Restrict network access to the UI and API.
- Back up the database securely.

### Q205. What is a Grafana service account?
A non-human identity used by automation or integrations to access Grafana APIs with assigned permissions. Use scoped tokens and rotate them.

### Q206. How should Prometheus scrape credentials be stored?
Use supported secret file references or protected configuration management, restrict file permissions, and avoid committing credentials to source control. Ensure configuration backups are encrypted and access-controlled.

### Q207. What is the risk of exposing `/metrics`?
Metrics can reveal hostnames, internal topology, software versions, request paths, tenant identifiers, and operational behavior. Protect endpoints and avoid sensitive/high-cardinality labels.

### Q208. How do you handle multi-tenancy?
Use separate Prometheus/Grafana instances or a supported multi-tenant metrics backend when isolation is required. Grafana organizations alone do not automatically provide isolation in the underlying Prometheus data source.

## 13. Storage, Retention, and Performance

### Q209. Where does Prometheus store data?
Prometheus local TSDB data is stored under the configured `--storage.tsdb.path`, commonly `/var/lib/prometheus`.

### Q210. What is Prometheus retention?
The duration or size limit controlling how long local TSDB data is retained. It can be configured by time and/or size depending on version and flags.

### Q211. How do you configure retention?
Example:
```text
--storage.tsdb.retention.time=30d
--storage.tsdb.retention.size=200GB
```
Size retention is a cap, not a guarantee of exact retained days. Plan disk headroom for compaction and operational overhead.

### Q212. How much disk does Prometheus need?
Estimate from active series, scrape interval, sample rate, retention, label churn, and observed bytes per sample in the actual workload. Measure real growth after deployment rather than relying only on generic estimates.

### Q213. What affects Prometheus memory usage?
Active series/cardinality, scrape volume, query concurrency and complexity, rule evaluation, label churn, and head block size. Memory requirements should be measured under representative load.

### Q214. What is compaction?
Prometheus merges smaller TSDB blocks into larger blocks to improve storage efficiency and query behavior. Compaction requires disk and I/O headroom.

### Q215. What is the WAL?
The Write-Ahead Log records recent samples before they are compacted into persistent blocks. It supports crash recovery. Do not manually delete WAL files while Prometheus is running.

### Q216. What is the head block?
The in-memory and on-disk active portion of the TSDB containing recent data before block compaction.

### Q217. Why can Prometheus disk usage grow unexpectedly?
High-cardinality labels, shorter scrape intervals, new targets, increased metric volume, longer retention, label churn, and duplicate scrape jobs can all increase storage.

### Q218. How do you reduce cardinality?
Remove unbounded labels at instrumentation/source, avoid user/request IDs, drop unnecessary series with metric relabeling, reduce target duplication, and review exporter collectors. Dropping metrics at scrape time still incurs some exporter/network cost.

### Q219. How do you diagnose slow PromQL queries?
Inspect query execution time and query log where enabled, test expressions in smaller pieces, reduce range/series, check cardinality, review Grafana step/resolution, and create recording rules for repeated expensive calculations.

### Q220. What is the query step?
The interval between evaluation points for a range query. A very small step over a long time range can produce many points and expensive queries.

### Q221. What is remote write?
Prometheus remote write sends samples to a compatible remote metrics system. It is used for long-term storage, centralized metrics, or multi-cluster aggregation.

### Q222. What is remote read?
It allows Prometheus to query data from a remote storage system that supports the remote-read API. It is not a universal substitute for a purpose-built long-term query backend.

### Q223. What is a Thanos sidecar?
A component that works with Prometheus to expose/query local data and upload TSDB blocks to object storage, enabling global querying and long-term retention in a Thanos architecture.

### Q224. What is VictoriaMetrics or Mimir?
They are scalable metrics storage/query systems that can complement or replace parts of a Prometheus deployment for long-term storage, high availability, and multi-tenancy. Their architecture and operational trade-offs differ.

## 14. High Availability, Federation, and Scaling

### Q225. Is one Prometheus server highly available?
No. A single Prometheus server is a monitoring single point of failure. For HA, run independent Prometheus replicas scraping the same targets and configure alert delivery and dashboard querying appropriately.

### Q226. How does Prometheus HA commonly work?
Two or more independent Prometheus servers scrape the same targets with equivalent configuration. They have separate local storage. A global query layer or deduplication-capable backend can combine replica data.

### Q227. Does Prometheus have native data replication between replicas?
Prometheus local TSDB replicas do not automatically replicate their local blocks to each other. HA is commonly achieved through independent replicas and external systems for global query/long-term storage.

### Q228. What is federation?
Federation allows one Prometheus server to scrape selected time-series from another Prometheus server, often for hierarchical aggregation or cross-environment views.

### Q229. When should federation be used?
It can help aggregate selected metrics from multiple Prometheus servers or create hierarchical monitoring. It is not the same as a scalable global storage/query system and requires careful metric selection.

### Q230. What is external labeling in HA?
External labels identify cluster, environment, region, and replica. A downstream system can use replica labels to distinguish and deduplicate samples.

### Q231. What is Thanos?
Thanos is a set of components that extend Prometheus with global querying, object-storage-backed long-term data, and HA deduplication. Components commonly include Sidecar, Query, Store Gateway, Compactor, and Ruler/Receive depending on architecture.

### Q232. What is Prometheus Operator?
A Kubernetes operator that manages Prometheus-related resources through custom resource definitions, including Prometheus, ServiceMonitor, PodMonitor, and PrometheusRule.

### Q233. What is ServiceMonitor?
A Prometheus Operator custom resource that defines how to discover and scrape services based on Kubernetes labels and endpoints.

### Q234. What is PodMonitor?
A custom resource that defines scraping of Pods directly based on label selectors and endpoint definitions.

### Q235. What is a PrometheusRule?
A custom resource containing Prometheus recording and alerting rules managed by the Prometheus Operator.

### Q236. What is remote write receiver?
A Prometheus feature that can accept remote-write traffic when enabled, subject to version and operational considerations. It is not automatically a replacement for a scalable remote-write backend.

## 15. Kubernetes Monitoring

### Q237. What should be monitored in Kubernetes?
- Control plane and API server availability/latency.
- Nodes: CPU, memory, filesystem, network, pressure.
- Pods/containers: CPU, memory, restarts, OOM, throttling.
- Workloads: desired vs available replicas, rollout status.
- Cluster networking and DNS.
- Persistent volumes and storage capacity.
- Ingress/service request rate, latency, and errors.
- Kubernetes events and application metrics.

### Q238. What is kube-state-metrics?
It exposes Kubernetes object state as Prometheus metrics, such as Deployment desired/available replicas, Pod phase, node conditions, and resource object metadata. It does not collect container resource usage itself.

### Q239. What is cAdvisor?
A container resource usage and performance metrics collector. In Kubernetes, container metrics may be exposed through kubelet/cAdvisor endpoints depending on the cluster/runtime configuration.

### Q240. What is metrics-server?
A Kubernetes component that provides resource metrics for APIs such as `kubectl top` and autoscaling. It is not a long-term Prometheus monitoring system.

### Q241. Why is `kubectl top` different from Prometheus?
`kubectl top` uses the Kubernetes resource metrics pipeline, commonly metrics-server, and is intended for current resource metrics. Prometheus stores time-series and supports historical analysis, alerting, and richer queries.

### Q242. How do you monitor Pod restarts?
A common kube-state-metrics query:
```promql
increase(kube_pod_container_status_restarts_total[15m])
```
Use labels and filters appropriate to the cluster and workload.

### Q243. How do you monitor Deployment availability?
Example:
```promql
kube_deployment_status_replicas_available
<
kube_deployment_spec_replicas
```
Ensure the two series are matched correctly by namespace/deployment labels and account for zero desired replicas.

### Q244. How do you monitor node readiness?
A common kube-state-metrics metric:
```promql
kube_node_status_condition{condition="Ready",status="true"} == 0
```
Validate metric labels and exporter version.

### Q245. How do you monitor container CPU usage?
Depending on the cluster's cAdvisor metric availability:
```promql
sum by (namespace, pod, container) (
  rate(container_cpu_usage_seconds_total{container!="",image!=""}[5m])
)
```
Filter infrastructure/empty containers and validate the metric source.

### Q246. How do you monitor container memory?
```promql
sum by (namespace, pod, container) (
  container_memory_working_set_bytes{container!="",image!=""}
)
```
Compare usage with configured requests/limits and workload-specific expectations.

### Q247. How do you monitor CPU throttling?
Use available cAdvisor metrics such as throttled periods and total periods:
```promql
sum by (namespace, pod, container) (
  rate(container_cpu_cfs_throttled_periods_total[5m])
)
/
sum by (namespace, pod, container) (
  rate(container_cpu_cfs_periods_total[5m])
)
```
Metric availability and cgroup implementation vary by cluster/runtime.

### Q248. What is the difference between kube-state-metrics and cAdvisor?
kube-state-metrics reports Kubernetes API object state. cAdvisor reports container resource usage and performance statistics.

### Q249. How do you monitor Kubernetes persistent volumes?
Use kube-state-metrics for PVC/PV object state and kubelet/filesystem metrics for actual capacity and usage. Alert on pending claims, failed mounts, low available capacity, and volume errors.

### Q250. What is the Prometheus Operator's role?
It automates configuration and lifecycle of Prometheus and related components in Kubernetes, reducing manual scrape configuration and integrating with Kubernetes service discovery.

## 16. Linux and Enterprise Service Monitoring

### Q251. How do you monitor Linux load average?
```promql
node_load1
node_load5
node_load15
```
Interpret load relative to CPU count and workload type; load average includes runnable and uninterruptible tasks on Linux.

### Q252. How do you monitor disk I/O utilization?
Use Node Exporter disk statistics such as read/write time and I/O time metrics. Metric names and availability depend on exporter version/collector. Correlate latency, throughput, queue depth, and device type.

### Q253. How do you monitor filesystem inode usage?
Where Node Exporter exposes inode metrics:
```promql
100 * (1 -
  node_filesystem_files_free
  /
  node_filesystem_files
)
```
Exclude pseudo filesystems and validate mount labels.

### Q254. How do you monitor systemd services?
Use a suitable systemd exporter or textfile collector script, with carefully controlled metric names and labels. Avoid running broad privileged commands from the exporter.

### Q255. What is the Node Exporter textfile collector?
It allows batch jobs or scripts to write Prometheus-format metrics to files that Node Exporter reads. It is useful for scheduled jobs, not for long-running service metrics that should be directly exposed.

### Q256. How should a textfile collector script work?
Write to a temporary file and atomically rename it into the collector directory. Include a timestamp or success metric, handle errors, and avoid unbounded labels.

### Q257. How do you monitor NTP/time synchronization?
Use an exporter or textfile integration to expose synchronization status and offset from the host time service. Time drift can affect TLS, logs, distributed systems, and alert evaluation.

### Q258. How do you monitor certificate expiration across many services?
Use Blackbox Exporter probes or service-native certificate metrics. Track days to expiry, probe success, and target inventory; alert at multiple thresholds such as 30, 14, and 7 days.

### Q259. How do you monitor DNS?
Use Blackbox Exporter DNS probes or dedicated DNS exporter metrics. Monitor resolution success, response time, expected answers, and multiple resolvers/locations.

### Q260. How do you monitor a TCP service?
Use Blackbox Exporter TCP probes to verify connection establishment and optionally protocol-specific behavior. A successful TCP handshake does not prove the application is healthy.

### Q261. How do you monitor HTTP services?
Use Blackbox Exporter HTTP probes for status code, latency, TLS expiry, and response validation. Prefer a health endpoint that checks meaningful dependencies without creating excessive load.

### Q262. How do you monitor a message queue?
Monitor queue depth, age of oldest message, publish/consume rate, consumer count, unacked messages, disk/memory alarms, and broker availability. Queue depth alone is not enough; include message age and throughput.

### Q263. How do you monitor databases?
Monitor availability, connections, query/transaction rates, latency, locks, replication lag, cache hit behavior, disk growth, checkpoints, and backup status. Use least-privilege exporter accounts and avoid expensive monitoring queries.

### Q264. How do you monitor a load balancer?
Monitor frontend/backend availability, connection counts, request rates, response codes, queue depth, latency, and configuration reload status.

## 17. Troubleshooting Runbooks

### Q265. Prometheus target is DOWN. What do you check?
```bash
curl -v http://TARGET:PORT/metrics
nc -vz TARGET PORT
getent hosts TARGET
```
Then inspect Prometheus Targets page, `up`, Prometheus logs, firewall, routing, TLS/authentication, exporter process, and metrics path.

### Q266. Prometheus shows `context deadline exceeded`.
The scrape did not complete before timeout. Check exporter latency, target CPU/memory, network latency/loss, metric payload size, scrape timeout, and whether the exporter performs expensive queries.

### Q267. Prometheus reports `connection refused`.
The host is reachable but no process is accepting the connection at that address/port, or a firewall actively rejects it. Verify service status, bind address, port, and container/host port mapping.

### Q268. Prometheus reports DNS lookup failure.
Check resolver configuration on the Prometheus host/container, DNS reachability, search domains, target name, service discovery output, and transient DNS failures.

### Q269. Prometheus configuration reload fails.
Validate YAML and rule files with `promtool`, inspect Prometheus logs, confirm file permissions, and verify that the reload endpoint/lifecycle signal is configured and reachable.

### Q270. Prometheus is consuming too much memory.
Inspect active series/cardinality, scrape volume, label churn, query concurrency, rule evaluation, and head series. Reduce unbounded labels, remove unnecessary metrics, tune scrape intervals, and consider sharding or a remote storage architecture.

### Q271. Prometheus disk is filling rapidly.
Check TSDB growth, retention, active series, scrape intervals, duplicate targets, WAL/compaction status, and filesystem capacity. Do not delete TSDB files manually while the service is running.

### Q272. Grafana cannot connect to Prometheus.
From the Grafana server/container, test DNS and HTTP connectivity to the Prometheus URL. Check proxy mode, URL, TLS CA, credentials, firewall, data source configuration, and Prometheus API health.

### Q273. Grafana dashboard shows No data.
Test the query in Explore, inspect variable values, selected time range, data source, labels, permissions, and target scrape status. Confirm that the metric exists in Prometheus.

### Q274. Grafana displays `Bad Gateway`.
Check reverse proxy/upstream configuration, Grafana service status, listening port, network reachability, timeout, and Grafana logs. Determine whether the error is from the proxy or Grafana itself.

### Q275. Grafana login fails after SSO changes.
Check authentication provider configuration, redirect/callback URL, proxy headers, cookie settings, user mapping, and server logs. Preserve a documented break-glass admin path under secure control.

### Q276. Alert rule is not firing.
Check the expression in Prometheus, label filters, evaluation interval, `for` duration, rule file loading, rule health, and whether the metric exists. Inspect the rule's active/pending/firing state.

### Q277. Alert fires but no notification arrives.
Check Prometheus alert delivery, Alertmanager targets, route matchers, receiver, inhibition/silence, notification logs, SMTP/webhook credentials, DNS, TLS, and firewall.

### Q278. Alerts are duplicated.
Check multiple Prometheus replicas, external labels, Alertmanager clustering, duplicate rules, grouping labels, and whether two independent alerting systems are sending the same event.

### Q279. Alertmanager route does not match.
Inspect alert labels and route matchers exactly, including case and regex. Confirm route order, `continue`, inherited receiver, and configuration reload.

### Q280. Blackbox probe fails but the application works.
Check probe location/network path, module configuration, DNS resolver, TLS verification, expected status code, proxy, and whether the target behaves differently from the Prometheus host.

### Q281. Node Exporter is up but some metrics are missing.
Check enabled/disabled collectors, permissions, kernel support, filesystem filters, exporter version, and scrape relabeling. Some metrics are intentionally unavailable on certain operating systems.

### Q282. A PromQL query is slow.
Reduce time range and series count, inspect cardinality, use selective label matchers, avoid unnecessary joins, review Grafana query step, and create recording rules for repeated heavy expressions.

### Q283. Grafana dashboard works for admin but not a viewer.
Check folder/dashboard permissions, data source permissions, team membership, organization, and whether the data source uses proxy or browser access.

### Q284. Prometheus target count suddenly increases.
Check service discovery, Kubernetes selectors, duplicate scrape jobs, file-SD updates, relabeling, and deployment changes. Look for accidental discovery of every Pod/container.

## 18. Backup, Upgrade, and Disaster Recovery

### Q285. How do you back up Prometheus?
Use supported TSDB snapshot functionality where enabled, or a consistent filesystem/storage snapshot procedure. Back up configuration, rule files, service definitions, and relevant external labels. Test restore regularly.

### Q286. What is the Prometheus snapshot API?
When admin APIs are enabled, the TSDB snapshot endpoint can create a consistent snapshot. Enabling admin APIs increases operational risk; protect the endpoint and use it only in a controlled environment.

### Q287. Should Prometheus data be backed up if it can be rebuilt?
Monitoring history may be essential for incident analysis, capacity planning, compliance, and SLO reporting. Define retention and recovery requirements rather than assuming it is disposable.

### Q288. How do you back up Alertmanager?
Back up configuration and, where needed, persistent state such as silences and notification log data according to the deployment architecture. In HA, follow the supported cluster recovery procedure.

### Q289. How do you back up Grafana?
Back up its database, configuration, provisioning files, plugins/versions as needed, and dashboards. If dashboards are provisioned from Git, ensure the repository and secrets are also protected.

### Q290. How do you upgrade Prometheus?
Review release notes, compatibility, TSDB and rule changes, exporter compatibility, and security advisories. Back up data/config, test in staging, upgrade one HA replica at a time where architecture permits, and validate scrapes/rules/alerts.

### Q291. How do you upgrade Grafana?
Back up database and configuration, check plugin compatibility, review release notes, test dashboards and alerting, and use the supported migration path. For HA, follow the vendor's database and rolling-upgrade requirements.

### Q292. What is a monitoring-system RTO/RPO?
RTO is the target time to restore monitoring; RPO is the acceptable loss of historical monitoring data/configuration. Monitoring availability should be designed according to operational criticality.

### Q293. How do you test restore?
Restore into an isolated environment, verify configuration parsing, data availability, dashboard rendering, data-source connectivity, alert rule evaluation, and notification routing without sending unintended production alerts.

## 19. Advanced Topics

### Q294. What is exemplars?
Exemplars associate selected metric samples with trace identifiers or other high-cardinality context, enabling a jump from a metric spike to a representative trace without adding trace IDs as metric labels.

### Q295. What is native histogram support?
Prometheus supports native histogram data in relevant versions, offering a different histogram representation that can improve efficiency and resolution. Feature support and query behavior depend on Prometheus version and ecosystem compatibility.

### Q296. What is OpenMetrics?
An exposition format and standardization effort related to Prometheus metrics, adding features and interoperability conventions. Verify support across exporters and ingestion systems.

### Q297. What is the difference between Prometheus and OpenTelemetry?
Prometheus is a monitoring system and metrics ecosystem with its own data model and query/storage components. OpenTelemetry is a vendor-neutral observability framework for generating, collecting, and exporting telemetry. They can be used together.

### Q298. What is an OpenTelemetry Collector?
A vendor-neutral service that receives, processes, and exports telemetry. It can collect metrics, logs, and traces and route them to compatible backends.

### Q299. What is a remote-write queue?
Prometheus buffers and sends samples to remote-write endpoints using queues and shards. Monitor queue capacity, retries, dropped samples, and endpoint availability.

### Q300. What happens when remote write is unavailable?
Samples may queue and retry, but prolonged outages can cause backlog, memory pressure, and eventual sample loss depending on capacity and WAL behavior. Monitor remote-write health and design backend availability appropriately.

### Q301. What is exemplars' relationship to tracing?
Exemplars provide a link from an aggregate metric sample to a trace example. They are not a replacement for distributed tracing or a complete trace index.

### Q302. What is a burn-rate alert?
It detects how quickly a service consumes its error budget relative to the SLO. Multi-window, multi-burn-rate alerts can identify severe and sustained reliability regressions while reducing noise.

### Q303. What is multi-window multi-burn-rate alerting?
It evaluates error-budget burn over multiple short and long windows. The combination helps distinguish fast incidents from slower degradations and supports SLO-based alerting.

### Q304. What is a black-box synthetic transaction?
A scripted or externally executed workflow that tests a user journey, such as login or checkout. It validates more than a simple TCP port or health endpoint.

### Q305. What is label churn?
Frequent changes in label values create new time-series and stale old ones, increasing memory and storage costs. Stable labels are important for efficient TSDB operation.

### Q306. What is staleness in Prometheus?
Prometheus marks series as stale when they stop being returned or targets disappear, affecting query results. Staleness behavior matters when interpreting absent metrics and service-discovery changes.

### Q307. What is a stale marker?
An internal marker used to indicate that a time-series is no longer present at a given point. It helps PromQL avoid treating disappeared series as continuously valid.

### Q308. What is the difference between local TSDB and long-term metrics storage?
Local Prometheus TSDB is optimized for a single server's operational storage and query needs. Long-term/distributed systems add durability, global querying, deduplication, and scale, with additional components and operational complexity.

## 20. Production Scenarios

### Scenario 1 — A critical Linux host disappears from Prometheus

**Symptoms**
- Host panels show no recent data.
- `up{job="node"}` is 0 or the target is missing.

**Investigation**
```bash
curl -v http://HOST:9100/metrics
nc -vz HOST 9100
getent hosts HOST
systemctl status node_exporter
journalctl -u node_exporter -n 100 --no-pager
```
Inspect Prometheus Targets page, scrape errors, firewall, routing, DNS, exporter bind address, and service discovery.

**Resolution**
Restore the exporter or network path, correct target configuration, then verify `up == 1` and that expected metrics are present.

**Prevention**
Monitor exporter service health, target inventory, firewall changes, and host reachability from the Prometheus network.

### Scenario 2 — Prometheus memory usage grows continuously

**Investigation**
- Inspect active series and cardinality.
- Review top metric names/labels using TSDB status tools/API supported by the version.
- Compare target count and scrape sample count over time.
- Review recent exporter and application releases.
- Inspect query concurrency and recording rules.

**Resolution**
Remove unbounded labels at source, disable unnecessary collectors, drop unused metrics, correct duplicate scraping, and consider sharding or a remote backend if scale requires it.

**Prevention**
Cardinality budgets, review of metric instrumentation, and alerts on active series growth.

### Scenario 3 — Prometheus disk fills unexpectedly

**Investigation**
```bash
df -hT
du -sh /var/lib/prometheus
promtool tsdb analyze /var/lib/prometheus
```
Run TSDB analysis against a safe copy or during a suitable operational window, following tool/version guidance. Check retention, sample ingestion, cardinality, WAL, compaction, and filesystem headroom.

**Resolution**
Identify growth source, apply retention and cardinality corrections, expand storage if needed, and avoid deleting active TSDB files manually.

**Prevention**
Capacity forecasts, disk alerts, and retention policies aligned with real ingestion.

### Scenario 4 — Alert notifications are not delivered

**Investigation**
1. Confirm alert is firing in Prometheus.
2. Check Alertmanager targets and connectivity.
3. Inspect Alertmanager UI and logs.
4. Verify route matcher and receiver.
5. Check silence/inhibition.
6. Test SMTP/webhook DNS, TLS, firewall, and credentials.

**Resolution**
Fix the first failing stage and send a controlled test notification. Confirm both firing and resolved notifications.

**Prevention**
Monitor Alertmanager itself, maintain a test alert, and document receiver ownership/credential expiry.

### Scenario 5 — Grafana dashboards show No data after migration

**Investigation**
- Test the data source in Grafana.
- Run the exact query in Prometheus.
- Compare data source URL and network namespace.
- Check dashboard variables and data source UIDs.
- Compare time range and label names.
- Check proxy/TLS/authentication.

**Resolution**
Correct data source configuration and dashboard references, then verify a known metric and one representative dashboard before migrating all users.

**Prevention**
Provision data sources/dashboards declaratively and test migration in staging.

### Scenario 6 — CPU dashboard reports 100% but host is healthy

**Investigation**
Check whether the query sums CPU modes across cores or averages idle incorrectly. Verify labels, number of CPUs, rate window, and panel unit.

**Resolution**
Use a correct per-instance CPU utilization query:
```promql
100 * (1 - avg by (instance) (
  rate(node_cpu_seconds_total{mode="idle"}[5m])
))
```
Confirm panel unit is percent (0–100).

**Prevention**
Standardize reviewed recording rules and dashboard templates.

### Scenario 7 — Filesystem alert fires on temporary filesystems

**Investigation**
Inspect labels:
```promql
node_filesystem_size_bytes
```
Identify `fstype`, `mountpoint`, and device values for unwanted pseudo filesystems.

**Resolution**
Exclude only known non-actionable filesystem types/mounts. Keep real application, database, and root filesystems covered.

**Prevention**
Maintain an explicit filesystem inclusion/exclusion policy and test it across host types.

### Scenario 8 — High-cardinality metric causes performance degradation

**Symptoms**
Prometheus memory and disk rise, queries slow down, and compaction/ingestion pressure increases.

**Investigation**
Find metrics with unbounded labels such as request ID, user ID, session ID, or raw URL.

**Resolution**
Remove those labels at instrumentation source. If necessary, temporarily drop the metric/label through metric relabeling while a proper application fix is prepared.

**Prevention**
Review metric label design in code reviews and enforce cardinality budgets.

### Scenario 9 — Prometheus scrape duration approaches timeout

**Investigation**
Inspect:
```promql
scrape_duration_seconds
scrape_samples_scraped
scrape_samples_post_metric_relabeling
```
Check exporter CPU, endpoint latency, payload size, network, and scrape concurrency.

**Resolution**
Optimize exporter queries/collectors, reduce unnecessary metrics, adjust scrape interval/timeout carefully, and distribute scrape load if required.

**Prevention**
Alert on scrape duration and sample count anomalies.

### Scenario 10 — Blackbox Exporter says HTTPS probe failed

**Investigation**
Check DNS resolution, probe module, TLS verification, certificate chain, SNI, HTTP status matcher, redirect behavior, and network path from the exporter host.

**Resolution**
Correct the endpoint or trusted CA and use a probe module that matches expected behavior. Do not disable certificate validation to hide a real TLS issue.

**Prevention**
Probe from relevant network locations and monitor certificate expiry independently.

### Scenario 11 — Kubernetes Pods restart but node metrics look normal

**Investigation**
Use kube-state-metrics for restart counts and Pod status; inspect Pod events, container logs, OOMKilled state, readiness/liveness failures, and application metrics.

**Resolution**
Identify application crash, memory limit, probe configuration, dependency failure, or scheduling issue. Node health alone does not establish Pod health.

**Prevention**
Combine node, workload, application, and event monitoring.

### Scenario 12 — Prometheus HA replicas create duplicate alerts

**Investigation**
Check replica external labels, Alertmanager peer configuration, Prometheus alert delivery targets, and whether the same alert is being sent to separate independent Alertmanager clusters.

**Resolution**
Use a documented HA Alertmanager topology and stable external labels; verify deduplication behavior end to end.

**Prevention**
Test failover and duplicate-notification behavior before production.

### Scenario 13 — Grafana works locally but not through reverse proxy

**Investigation**
Check Grafana `root_url`, subpath settings, proxy headers, TLS termination, upstream port, websocket handling if used, and browser network errors.

**Resolution**
Align proxy path rewrites and Grafana URL configuration, then restart/reload and test login, dashboards, and alerting UI.

**Prevention**
Manage proxy and Grafana settings together as version-controlled configuration.

### Scenario 14 — Prometheus restart takes a long time

**Investigation**
Review WAL size/replay logs, TSDB block count, disk I/O, memory, filesystem health, and recent unclean shutdowns.

**Resolution**
Allow recovery to complete; do not delete WAL files. Check storage health and follow supported TSDB maintenance guidance.

**Prevention**
Use reliable storage, monitor shutdown/restart events, and keep disk capacity headroom.

### Scenario 15 — A deployment causes a sudden error-rate increase

**Investigation**
Correlate deployment annotations with RED metrics, compare affected service/instance versions, inspect logs/traces, and verify dependency behavior.

**Resolution**
Roll back the known-good artifact if impact is ongoing, then investigate the release. Ensure the dashboard uses the correct request population and error definition.

**Prevention**
Deployment annotations, SLO burn-rate alerts, canary analysis, and release-linked dashboards.

### Scenario 16 — Alert storm during a network outage

**Investigation**
Identify common root cause and dependent alerts. Review grouping, inhibition, and alert labels.

**Resolution**
Add or correct inhibition rules so a high-level network/cluster failure suppresses derivative symptoms while preserving critical independent alerts.

**Prevention**
Model dependency relationships and test alert routing during failure simulations.

### Scenario 17 — Prometheus remote write backlog grows

**Investigation**
Inspect remote-write queue metrics, endpoint availability/latency, network errors, retry behavior, sample ingestion rate, and backend capacity.

**Resolution**
Restore backend/network, scale or repair receiving capacity, and tune queue/shard settings only with measured evidence. Confirm whether samples were dropped.

**Prevention**
Alert on pending samples, retries, failed samples, and remote endpoint health.

### Scenario 18 — Monitoring server itself is unavailable

**Investigation**
Check host health, systemd, disk/inodes, OOM events, network, TLS/proxy, and service logs. Use independent monitoring from another failure domain.

**Resolution**
Restore the service or fail over to a healthy replica/query path. Validate targets, rules, Alertmanager connectivity, and Grafana data source.

**Prevention**
Monitor monitoring infrastructure independently, maintain HA, and test restore/failover.

### Scenario 19 — Certificate expiration causes many scrape failures

**Investigation**
Correlate scrape failures with TLS errors and certificate expiry metrics. Check server and client certificate chains, hostname SANs, and trust stores.

**Resolution**
Renew and deploy the correct certificate chain, reload services as required, and verify from the Prometheus host.

**Prevention**
Blackbox certificate-expiry alerts at multiple thresholds and centralized certificate inventory.

### Scenario 20 — Need to design monitoring for a new enterprise service

**Design**
1. Identify service owners, dependencies, critical user journeys, and SLOs.
2. Define RED metrics for the application.
3. Define USE metrics for host, container, database, and queue dependencies.
4. Add black-box probes from relevant network zones.
5. Choose bounded labels and stable metric names.
6. Configure scrape discovery, TLS/authentication, and retention.
7. Create recording rules for common queries.
8. Create actionable alerts with runbooks and ownership.
9. Build dashboards for overview, service, dependency, and infrastructure.
10. Test outage, latency, saturation, and notification paths.

**Acceptance criteria**
Every critical service has an owner, availability probe, service metrics, dependency visibility, actionable alerts, a dashboard, and a tested incident/restore procedure.

## 21. Best Practices and Operational Checklists

### Prometheus deployment checklist
- [ ] Dedicated service account and least-privilege filesystem permissions.
- [ ] Supported and pinned Prometheus version.
- [ ] Configuration and rules under version control.
- [ ] `promtool` validation in CI.
- [ ] Scrape intervals and timeouts sized appropriately.
- [ ] Service discovery and relabeling reviewed.
- [ ] Cardinality and sample volume monitored.
- [ ] Retention and disk headroom defined.
- [ ] TLS/authentication/network restrictions applied.
- [ ] Prometheus self-monitoring and independent availability checks enabled.
- [ ] Backup and restore tested.
- [ ] HA and long-term storage needs documented.

### Exporter checklist
- [ ] Dedicated least-privilege service account.
- [ ] Exporter version pinned and patched.
- [ ] Only required collectors enabled.
- [ ] Endpoint reachable only from monitoring network.
- [ ] Credentials and TLS handled securely.
- [ ] Metric names and labels reviewed for cardinality.
- [ ] Exporter process and scrape success monitored.

### Alerting checklist
- [ ] Alerts represent user impact or actionable risk.
- [ ] `for` duration avoids transient noise.
- [ ] Severity and ownership labels are consistent.
- [ ] Summary, description, dashboard, and runbook are present.
- [ ] Alertmanager routes and receivers tested.
- [ ] Grouping, inhibition, and silences are governed.
- [ ] Monitoring pipeline failures are alerted independently.
- [ ] Duplicate rules across Prometheus/Grafana are avoided.

### Grafana checklist
- [ ] TLS and SSO/authentication configured.
- [ ] Anonymous access disabled unless explicitly approved.
- [ ] Admin access restricted.
- [ ] Data sources provisioned and secured.
- [ ] Dashboards stored in version control/provisioning.
- [ ] Folder and team permissions reviewed.
- [ ] Plugins approved and version-controlled.
- [ ] Database/configuration backups tested.
- [ ] Dashboard queries are efficient and use correct units.
- [ ] Alert ownership is clear between Grafana and Alertmanager.

### Incident response checklist
1. Confirm the symptom from an independent signal.
2. Establish scope: host, service, cluster, region, or monitoring pipeline.
3. Check recent deployments and infrastructure changes.
4. Inspect metrics, logs, traces, and events.
5. Identify root cause before applying broad changes.
6. Mitigate safely and communicate impact.
7. Verify recovery from the user perspective.
8. Record timeline, evidence, and follow-up actions.
9. Improve alerting/runbooks to prevent recurrence.

## 22. Essential Command Reference

### Prometheus
```bash
prometheus --version
promtool --version
promtool check config /etc/prometheus/prometheus.yml
promtool check rules /etc/prometheus/rules/*.yml
promtool test rules /etc/prometheus/tests/*.yml
systemctl status prometheus
journalctl -u prometheus -f
curl -s http://localhost:9090/-/healthy
curl -s http://localhost:9090/-/ready
```

### Prometheus API examples
```bash
# Query instant vector
curl -G http://localhost:9090/api/v1/query \
  --data-urlencode 'query=up'

# Query range
curl -G http://localhost:9090/api/v1/query_range \
  --data-urlencode 'query=rate(http_requests_total[5m])' \
  --data-urlencode 'start=2026-01-01T00:00:00Z' \
  --data-urlencode 'end=2026-01-01T01:00:00Z' \
  --data-urlencode 'step=30s'

# Targets
curl -s http://localhost:9090/api/v1/targets
```
Use authentication/TLS options appropriate to the deployment. Do not expose administrative APIs publicly.

### Node Exporter
```bash
systemctl status node_exporter
journalctl -u node_exporter -f
curl -s http://localhost:9100/metrics | head
```

### Alertmanager
```bash
amtool --version
amtool check-config /etc/alertmanager/alertmanager.yml
systemctl status alertmanager
journalctl -u alertmanager -f
curl -s http://localhost:9093/-/healthy
```

### Grafana
```bash
systemctl status grafana-server
journalctl -u grafana-server -f
curl -s http://localhost:3000/api/health
```

### Linux diagnostics
```bash
uptime
free -h
df -hT
df -ih
ss -lntp
ip route
getent hosts prometheus.example.com
timedatectl
journalctl -p warning --since "1 hour ago"
```

### Quick PromQL reference
```promql
# Targets down
up == 0

# Host CPU utilization
100 * (1 - avg by (instance) (
  rate(node_cpu_seconds_total{mode="idle"}[5m])
))

# Memory utilization
100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)

# Filesystem utilization
100 * (1 -
  node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"}
  /
  node_filesystem_size_bytes{fstype!~"tmpfs|overlay"}
)

# Network receive throughput (bits/sec)
rate(node_network_receive_bytes_total[5m]) * 8

# HTTP request rate
sum by (job) (rate(http_requests_total[5m]))

# HTTP 5xx percentage
100 *
sum(rate(http_requests_total{code=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))

# p95 latency from histogram
histogram_quantile(
  0.95,
  sum by (le, job) (rate(http_request_duration_seconds_bucket[5m]))
)

# Certificate expiry in days
(probe_ssl_earliest_cert_expiry - time()) / 86400

# Container restart increase (Kubernetes)
increase(kube_pod_container_status_restarts_total[15m])
```

---

## Final Interview Preparation Advice

For a senior infrastructure or DevOps interview, be ready to explain:
1. How Prometheus discovers and scrapes targets and stores samples.
2. How labels, cardinality, scrape intervals, and retention affect resource consumption.
3. How to write correct PromQL for counters, gauges, rates, ratios, and histograms.
4. How recording rules and Alertmanager reduce query cost and notification noise.
5. How Grafana data sources, dashboards, provisioning, permissions, and alerting work.
6. How to monitor Linux, databases, message brokers, storage, load balancers, and Kubernetes.
7. How to design HA, federation, remote write, long-term storage, backup, and disaster recovery.
8. How to troubleshoot the monitoring system itself when it is unavailable.

A strong operational answer follows this sequence: **symptom → scope → evidence → root cause → safe remediation → validation → prevention**.
