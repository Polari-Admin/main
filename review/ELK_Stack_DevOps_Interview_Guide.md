# ELK Stack / Elastic Stack — DevOps & System Administrator Interview Guide

> **Language:** English  
> **Level:** Beginner to Senior / Expert  
> **Audience:** DevOps Engineers, Linux/System Administrators, Infrastructure Engineers, Platform Engineers, SREs  
> **Focus:** Enterprise deployment, Linux operations, production troubleshooting, high availability, security, capacity planning, and real-world incident handling.

---

## Table of Contents

1. [ELK Stack Fundamentals](#1-elk-stack-fundamentals)
2. [Architecture and Data Flow](#2-architecture-and-data-flow)
3. [Elasticsearch Architecture and Internals](#3-elasticsearch-architecture-and-internals)
4. [Elasticsearch Installation and Linux Operations](#4-elasticsearch-installation-and-linux-operations)
5. [Cluster Design, Nodes, and High Availability](#5-cluster-design-nodes-and-high-availability)
6. [Indices, Shards, Replicas, and Mappings](#6-indices-shards-replicas-and-mappings)
7. [Index Lifecycle Management and Data Retention](#7-index-lifecycle-management-and-data-retention)
8. [Logstash Architecture and Configuration](#8-logstash-architecture-and-configuration)
9. [Beats and Elastic Agent](#9-beats-and-elastic-agent)
10. [Kafka Integration and Buffering](#10-kafka-integration-and-buffering)
11. [Kibana Administration](#11-kibana-administration)
12. [Ingestion Pipelines, Parsing, and Data Quality](#12-ingestion-pipelines-parsing-and-data-quality)
13. [Security, TLS, Authentication, and RBAC](#13-security-tls-authentication-and-rbac)
14. [Monitoring and Observability](#14-monitoring-and-observability)
15. [Performance and Capacity Planning](#15-performance-and-capacity-planning)
16. [Backup, Restore, Upgrade, and Disaster Recovery](#16-backup-restore-upgrade-and-disaster-recovery)
17. [Docker, Kubernetes, and CI/CD Integration](#17-docker-kubernetes-and-cicd-integration)
18. [Troubleshooting Methodology and Commands](#18-troubleshooting-methodology-and-commands)
19. [Senior / Expert Interview Questions](#19-senior--expert-interview-questions)
20. [Real-World Production Scenarios](#20-real-world-production-scenarios)
21. [Production Best Practices](#21-production-best-practices)
22. [Operational Runbooks and Quick Reference](#22-operational-runbooks-and-quick-reference)
23. [Senior Interview Discussion Topics](#23-senior-interview-discussion-topics)
24. [Final Interview Checklist](#24-final-interview-checklist)

---

# 1. ELK Stack Fundamentals

## Q1. What is the ELK Stack?

**Answer:**

ELK traditionally refers to three products:

- **Elasticsearch:** Distributed search and analytics engine used to store, index, search, and aggregate data.
- **Logstash:** Data processing pipeline that receives, transforms, enriches, and forwards events.
- **Kibana:** Web interface for searching, visualizing, exploring, and managing data stored in Elasticsearch.

In modern Elastic Stack deployments, the architecture may also include:

- **Beats:** Lightweight data shippers such as Filebeat, Metricbeat, and Auditbeat.
- **Elastic Agent:** A unified agent that can collect logs, metrics, and security data.
- **Fleet:** Centralized management for Elastic Agents.
- **Kafka:** Optional durable message buffer between log shippers and processing systems.
- **Elasticsearch ingest pipelines:** Server-side processing pipelines that transform documents before indexing.

A typical log pipeline is:

```text
Applications / Servers
        |
        v
     Filebeat
        |
        v
      Kafka
        |
        v
     Logstash
        |
        v
  Elasticsearch
        |
        v
      Kibana
```

## Q2. Why do organizations use the ELK Stack?

**Answer:**

Common use cases include:

1. Centralized log collection from many servers and applications.
2. Searching logs across multiple systems from one interface.
3. Troubleshooting application and infrastructure incidents.
4. Security monitoring and audit-log analysis.
5. Operational dashboards and alerting.
6. Capacity and performance analysis.
7. Compliance and log-retention requirements.
8. Correlation of events across distributed services.

The main benefit is centralized visibility. Instead of connecting to every server and searching local log files, operators can query logs from a central platform.

## Q3. What is the difference between ELK and Elastic Stack?

**Answer:**

ELK originally describes Elasticsearch, Logstash, and Kibana. Elastic Stack is the broader product family and includes Beats, Elastic Agent, Fleet, integrations, and security/observability capabilities.

## Q4. Is Elasticsearch a traditional relational database?

**Answer:**

No. Elasticsearch is a distributed document-oriented search and analytics engine built on Apache Lucene.

| Relational database | Elasticsearch |
|---|---|
| Database, tables, rows | Cluster, indices, documents |
| Columns | Fields |
| SQL transactions | Distributed document operations |
| Primary/foreign keys | Document IDs and application-defined relationships |
| Strong relational constraints | Flexible mappings and document model |
| Optimized for transactional workloads | Optimized for search and analytics |

Elasticsearch supports SQL-like querying in some contexts, but it should not automatically be treated as a replacement for an OLTP relational database.

## Q5. What is a document?

**Answer:**

A document is a JSON object stored in an Elasticsearch index.

```json
{
  "@timestamp": "2026-12-13T08:30:00Z",
  "host": {
    "name": "app-server-01"
  },
  "service": {
    "name": "payment-api"
  },
  "log": {
    "level": "ERROR"
  },
  "message": "Database connection timeout"
}
```

A document contains fields that can be indexed, searched, filtered, and aggregated.

## Q6. What is an index?

**Answer:**

An index is a logical collection of documents with compatible mappings and settings. It is implemented as one or more primary shards and optionally replica shards.

An index is not equivalent to a single file or a single server. Its shards may be distributed across several Elasticsearch nodes.

## Q7. What is the difference between a log, an event, and a metric?

**Answer:**

- **Log:** A record describing something that happened, often with a message and timestamp.
- **Event:** A structured representation of an occurrence. Logs are one common type of event.
- **Metric:** A numeric measurement over time, such as CPU usage, memory consumption, or request count.

Logs are generally event-oriented and may contain high-cardinality text. Metrics are usually numeric time-series data and are often more efficient for long-term trend analysis.

## Q8. What is the difference between Elasticsearch and Logstash?

**Answer:**

Elasticsearch stores and indexes documents and provides search and aggregation APIs. Logstash is a pipeline engine that receives events, parses and transforms them, and sends them to outputs such as Elasticsearch or Kafka.

Logstash should not be considered the primary long-term storage layer.

## Q9. What is the difference between Filebeat and Logstash?

**Answer:**

Filebeat is a lightweight shipper installed close to the source. It reads log files and forwards events. Logstash is a more powerful processing engine with a large plugin ecosystem.

A common enterprise design uses Filebeat on application servers and a smaller number of centralized Logstash instances.

## Q10. What is the difference between Beats and Elastic Agent?

**Answer:**

Beats are separate lightweight shippers for specific data types. Elastic Agent provides a unified agent that can run multiple integrations and can be centrally managed through Fleet. The right choice depends on the Elastic version, integration requirements, operational model, and licensing.

---

# 2. Architecture and Data Flow

## Q11. Explain a production ELK architecture.

**Answer:**

A production architecture separates collection, buffering, processing, storage, and visualization.

```text
+----------------------+       +----------------------+
| Application Servers  |       | Kubernetes Cluster   |
| Filebeat             |       | Filebeat / Agent      |
+----------+-----------+       +-----------+----------+
           |                               |
           +---------------+---------------+
                           |
                           v
                  +----------------+
                  | Kafka Cluster  |
                  | KRaft / Brokers|
                  +-------+--------+
                          |
                          v
                  +----------------+
                  | Logstash Pool  |
                  | 2+ Instances   |
                  +-------+--------+
                          |
                          v
              +-------------------------+
              | Elasticsearch Cluster  |
              | 3+ Data/Eligible Nodes  |
              +------------+------------+
                           |
                           v
                  +----------------+
                  | Kibana         |
                  | Load Balanced  |
                  +----------------+
```

Important design principles:

- Do not make one Logstash instance a single point of failure.
- Use Kafka when buffering, replay, decoupling, or burst absorption is required.
- Use Elasticsearch node roles deliberately.
- Keep Elasticsearch data on persistent storage.
- Enable TLS and authentication on every production communication path.
- Define index templates and lifecycle policies before large-scale ingestion.
- Monitor queue depth, consumer lag, indexing latency, disk watermarks, and cluster health.

## Q12. Why put Kafka between Filebeat and Logstash?

**Answer:**

Kafka provides a durable, distributed buffer between producers and consumers.

Benefits:

1. Decouples log collection from Logstash availability.
2. Absorbs temporary ingestion bursts.
3. Allows consumers to catch up after an outage.
4. Supports replay within the configured retention window.
5. Enables multiple independent consumer groups.
6. Helps prevent temporary downstream failures from immediately propagating to every source server.

Kafka adds operational complexity. It must be sized, secured, monitored, and operated as a production cluster.

## Q13. What happens when Logstash is unavailable?

**Answer:**

If Filebeat publishes to Kafka, events can remain in Kafka until Logstash becomes available, provided Kafka has sufficient retention and disk capacity.

The operator should check:

```bash
systemctl status logstash
journalctl -u logstash -n 200 --no-pager
```

Kafka consumer lag:

```bash
kafka-consumer-groups.sh \
  --bootstrap-server kafka-01:9092 \
  --describe \
  --group logstash-consumer
```

Also verify:

- Kafka topic retention.
- Broker disk usage.
- Logstash consumer-group state.
- Elasticsearch output errors.
- Whether Logstash has enough workers and persistent queue capacity.

## Q14. What happens when Elasticsearch is unavailable?

**Answer:**

With Kafka in the pipeline, Logstash may retry or fail its output while Kafka retains unconsumed events only if the consumer has not already committed them. The exact behavior depends on the Logstash Kafka input and output configuration, acknowledgement behavior, and error handling.

A production design must explicitly validate delivery semantics. Do not assume that every pipeline provides exactly-once delivery.

Check:

```bash
systemctl status elasticsearch
curl -k -u USER:PASSWORD https://es-01:9200/_cluster/health?pretty
```

Then inspect Logstash logs, Kafka lag, Elasticsearch disk watermarks, write rejections, and thread-pool queues.

## Q15. What is at-most-once, at-least-once, and exactly-once delivery?

**Answer:**

- **At-most-once:** An event may be lost, but it is not delivered more than once.
- **At-least-once:** An event is retried until accepted, but duplicates may occur.
- **Exactly-once:** Each event affects the destination exactly once. This is difficult across independent systems.

Many practical log pipelines use at-least-once behavior and tolerate or prevent duplicates through stable event IDs and deterministic document IDs where appropriate.

## Q16. What is backpressure?

**Answer:**

Backpressure occurs when a downstream component cannot process data as quickly as the upstream component produces it.

Examples:

- Logstash cannot index into Elasticsearch quickly enough.
- Kafka consumers fall behind producers.
- Elasticsearch rejects bulk requests due to resource pressure.
- A full disk causes Elasticsearch indexing to stop.

The correct response is to identify the bottleneck, not simply increase every queue or add more workers.

## Q17. How do you identify the bottleneck in a log pipeline?

**Answer:**

Measure each stage:

| Stage | Useful indicators |
|---|---|
| Filebeat | Output errors, publish events, registry state, CPU and memory |
| Kafka | Broker disk, request latency, under-replicated partitions, consumer lag |
| Logstash | Events in/out, pipeline queue, worker utilization, output failures |
| Elasticsearch | Indexing pressure, write rejections, bulk latency, JVM, disk, shard health |
| Kibana | Query latency, server errors, Elasticsearch response time |

Compare input and output event rates over the same time interval.

---

# 3. Elasticsearch Architecture and Internals

## Q18. Explain the Elasticsearch cluster architecture.

**Answer:**

An Elasticsearch cluster is a group of nodes that share cluster state and distribute shards.

Core concepts:

- **Cluster:** The complete group of Elasticsearch nodes.
- **Node:** One running Elasticsearch process.
- **Cluster state:** Metadata about nodes, indices, mappings, settings, and shard allocation.
- **Shard:** A Lucene index unit that stores part of an Elasticsearch index.
- **Primary shard:** The main shard that accepts indexing operations for its shard group.
- **Replica shard:** A copy of a primary shard used for redundancy and additional search capacity.

## Q19. What is a shard?

**Answer:**

A shard is a Lucene index and the basic unit of data distribution in Elasticsearch.

An index with three primary shards distributes its documents among three primary shard instances. Each primary can have zero or more replicas.

More shards are not always better. Excessive shard counts increase heap usage, cluster-state overhead, file handles, and operational complexity.

## Q20. What is a replica shard?

**Answer:**

A replica is a copy of a primary shard. Replicas provide fault tolerance and can serve search requests.

A replica is not a substitute for a backup. If a user deletes documents or an index, that change can be replicated.

## Q21. What is the difference between primary and replica shards?

**Answer:**

- Each document is routed to a primary shard.
- Replicas copy the primary shard's data.
- Primary and replica copies of the same shard group cannot be allocated to the same node.
- Replicas can serve search traffic.
- Replicas improve availability but consume storage and recovery bandwidth.

## Q22. What is the inverted index?

**Answer:**

The inverted index is a core Lucene data structure that maps terms to the documents containing those terms. It makes full-text search efficient.

For example, instead of scanning every document for the word `timeout`, the search engine can look up the term in the inverted index.

## Q23. What is a refresh?

**Answer:**

A refresh makes recently indexed documents searchable by opening new Lucene segments. It is not the same as a durable disk commit.

A very frequent refresh interval can reduce indexing throughput. For high-volume ingestion, the refresh interval may be increased after evaluating the acceptable search visibility delay.

## Q24. What is a flush?

**Answer:**

A flush performs a Lucene commit and starts a new translog generation. Elasticsearch manages flush operations automatically. Operators should not routinely force flushes without a specific reason.

## Q25. What is the translog?

**Answer:**

The translog records operations that have been acknowledged but may not yet be included in a Lucene commit. It helps Elasticsearch recover recent operations after a failure.

## Q26. What is a segment?

**Answer:**

A Lucene segment is an immutable data structure containing indexed documents. Elasticsearch periodically merges segments to reduce overhead and improve search efficiency.

Large merge activity can consume CPU and disk I/O, so storage performance matters.

## Q27. What is the difference between text and keyword fields?

**Answer:**

- `text`: Analyzed for full-text search. Suitable for messages and descriptions.
- `keyword`: Stored as an exact value. Suitable for host names, service names, status codes, IDs, and aggregations.

Example:

```json
{
  "mappings": {
    "properties": {
      "message": { "type": "text" },
      "service.name": { "type": "keyword" },
      "http.response.status_code": { "type": "integer" },
      "@timestamp": { "type": "date" }
    }
  }
}
```

## Q28. What is a mapping?

**Answer:**

A mapping defines how fields are stored and indexed: their data types, analyzers, date formats, and other field behavior.

Dynamic mapping can automatically infer fields, but uncontrolled dynamic fields can create mapping explosion and inconsistent data types.

## Q29. What is a data stream?

**Answer:**

A data stream is a logical abstraction for append-oriented time-series data such as logs and metrics. It writes to backing indices and works with index templates and lifecycle management.

Use data streams when their lifecycle and append-oriented behavior match the data model. Do not blindly convert every legacy index pattern to a data stream without reviewing integrations and query behavior.

## Q30. What is the difference between an alias and a data stream?

**Answer:**

An alias is a pointer to one or more indices and can support application-level indirection or reindexing. A data stream is a managed abstraction over backing indices, designed for time-series data.

---

# 4. Elasticsearch Installation and Linux Operations

## Q31. What should be checked before installing Elasticsearch on Linux?

**Answer:**

Validate:

1. Supported operating system and Elastic version.
2. CPU, RAM, disk capacity, and storage latency.
3. Hostname resolution and network connectivity.
4. Kernel and file-descriptor limits.
5. Swap configuration.
6. JVM heap sizing.
7. Dedicated data and log paths.
8. TLS certificates and access policy.
9. Firewall rules.
10. Backup and monitoring strategy.

## Q32. How do you install Elasticsearch on Ubuntu?

**Answer:**

Use the official Elastic APT repository and a version-controlled package selection. In restricted environments, mirror the required packages internally and validate signatures.

Typical service operations:

```bash
sudo systemctl enable elasticsearch
sudo systemctl start elasticsearch
sudo systemctl status elasticsearch
```

Check logs:

```bash
sudo journalctl -u elasticsearch -f
sudo journalctl -u elasticsearch -n 200 --no-pager
```

Check package version:

```bash
dpkg -l | grep elasticsearch
```

Do not mix package versions across a cluster unless the documented rolling-upgrade compatibility rules explicitly allow it.

## Q33. How do you verify Elasticsearch is listening?

**Answer:**

```bash
sudo ss -lntp | grep -E '9200|9300'
```

- Port `9200` is normally the HTTP REST API.
- Port `9300` is normally used for node-to-node transport communication.

Test locally:

```bash
curl -k -u 'elastic:REDACTED' \
  https://127.0.0.1:9200/
```

Never expose the REST API directly to untrusted networks.

## Q34. What is the purpose of `elasticsearch.yml`?

**Answer:**

It contains node and cluster configuration such as:

- `cluster.name`
- `node.name`
- `node.roles`
- `network.host`
- `http.port`
- `transport.port`
- `path.data`
- `path.logs`
- discovery and cluster bootstrapping settings
- security and TLS settings

Example for a node in an established cluster:

```yaml
cluster.name: production-logs
node.name: es-data-01
node.roles: [ data_hot, ingest ]
network.host: 10.39.15.84
http.port: 9200
transport.port: 9300

path.data: /var/lib/elasticsearch
path.logs: /var/log/elasticsearch

discovery.seed_hosts:
  - 10.39.15.84:9300
  - 10.39.15.85:9300
  - 10.39.15.86:9300
```

This is an illustrative fragment, not a complete secure cluster bootstrap configuration. Discovery and initial cluster formation must follow the exact Elastic version's documented procedure.

## Q35. What is `vm.max_map_count` and why does Elasticsearch need it?

**Answer:**

Elasticsearch uses memory-mapped files. Linux must allow enough memory map areas.

Check:

```bash
sysctl vm.max_map_count
```

Set persistently when required by the installed version:

```bash
echo 'vm.max_map_count=262144' | sudo tee /etc/sysctl.d/99-elasticsearch.conf
sudo sysctl --system
```

Verify the effective value after applying it.

## Q36. Why should swap be disabled or minimized?

**Answer:**

Swapping Elasticsearch heap pages can cause long pauses and unpredictable latency. Many production deployments disable swap or configure the operating system and Elasticsearch memory locking appropriately.

Check:

```bash
free -h
swapon --show
```

Do not enable `bootstrap.memory_lock` without also configuring systemd limits and verifying that the process successfully locks memory.

## Q37. How do you configure file descriptor limits?

**Answer:**

Elasticsearch needs sufficient file descriptors for shards, segments, sockets, and other resources.

Check the running process:

```bash
PID=$(pgrep -f org.elasticsearch.bootstrap.Elasticsearch | head -1)
cat /proc/"$PID"/limits | grep -i 'open files'
```

For systemd-managed services, configure the service override rather than relying only on an interactive shell's `ulimit`.

```bash
sudo systemctl edit elasticsearch
```

Example:

```ini
[Service]
LimitNOFILE=65535
```

Then:

```bash
sudo systemctl daemon-reload
sudo systemctl restart elasticsearch
```

Validate the effective limit after restart.

## Q38. How should Elasticsearch heap be configured?

**Answer:**

Heap sizing depends on the installed version, node role, workload, and available RAM. A common starting principle is to allocate approximately half of system RAM to the JVM heap, while leaving substantial memory for the operating system filesystem cache and other native memory.

Do not exceed the documented compressed-oops threshold for the specific JVM/version. Prefer automatic heap sizing when supported and appropriate. Avoid setting heap equal to all available RAM.

Check JVM information:

```bash
curl -k -u USER:PASSWORD \
  'https://localhost:9200/_nodes/jvm?pretty'
```

## Q39. How do you change Elasticsearch configuration safely?

**Answer:**

1. Confirm the exact Elastic version and whether the setting is static or dynamic.
2. Back up the current configuration.
3. Change one controlled item at a time.
4. Validate YAML syntax and file permissions.
5. Restart only when required.
6. Check service logs and cluster health.
7. Confirm the effective setting through the API.
8. Record the change and rollback procedure.

## Q40. What Linux commands are useful when Elasticsearch is unhealthy?

**Answer:**

```bash
systemctl status elasticsearch
journalctl -u elasticsearch -n 300 --no-pager
free -h
df -hT
df -i
iostat -xz 1 5
vmstat 1 5
top
ps -ef | grep '[e]lasticsearch'
ss -lntp
dmesg -T | tail -100
```

These commands help identify service failures, memory pressure, disk exhaustion, I/O latency, CPU saturation, socket problems, and kernel-level errors.

---

# 5. Cluster Design, Nodes, and High Availability

## Q41. What are the main Elasticsearch node roles?

**Answer:**

Common roles include:

- `master`: Eligible to become elected master.
- `data`: General data role in older or simpler role layouts.
- `data_hot`, `data_warm`, `data_cold`, `data_frozen`: Data tiers.
- `ingest`: Runs ingest pipelines.
- `coordinating_only`: A node with no explicit master, data, or ingest role.
- `remote_cluster_client`: Supports remote cluster connections.
- `ml`: Machine-learning workloads where applicable.

The exact roles and recommended topology depend on the Elastic version and features in use.

## Q42. What is the master-eligible node responsible for?

**Answer:**

The elected master manages cluster-wide metadata and coordination, including index creation, shard allocation decisions, and cluster-state publication. It is not normally responsible for processing every search request.

A master-eligible node should be protected from excessive indexing and search workload where the topology supports dedicated master nodes.

## Q43. Why use three master-eligible nodes?

**Answer:**

Three master-eligible nodes provide a majority quorum of two. This allows the cluster to tolerate one master-eligible node failure while maintaining a quorum, assuming the nodes are deployed in independent failure domains.

A two-node master-eligible design does not provide the same failure tolerance.

## Q44. What is split brain?

**Answer:**

Split brain is a condition in which separate groups of nodes believe they can act as independent clusters or masters. Modern Elasticsearch uses quorum-based coordination to prevent this when configured correctly.

Never configure the initial master bootstrap setting as a permanent discovery mechanism. The initial bootstrap setting is for first cluster formation and must be handled according to the version-specific procedure.

## Q45. What is the difference between `discovery.seed_hosts` and `cluster.initial_master_nodes`?

**Answer:**

- `discovery.seed_hosts` lists addresses that nodes can contact to discover other nodes.
- `cluster.initial_master_nodes` identifies master-eligible nodes used for the initial formation of a brand-new cluster.

The initial bootstrap setting must not be casually copied into routine restart or scale-out configurations. Follow the documented bootstrap process for the exact version.

## Q46. What is shard allocation?

**Answer:**

Shard allocation is the process of assigning primary and replica shards to eligible nodes. Elasticsearch considers node roles, disk watermarks, allocation rules, awareness attributes, and cluster state.

Check allocation:

```bash
curl -k -u USER:PASSWORD \
  'https://localhost:9200/_cat/shards?v'
```

Explain why a shard is unassigned:

```bash
curl -k -u USER:PASSWORD \
  -X POST 'https://localhost:9200/_cluster/allocation/explain?pretty' \
  -H 'Content-Type: application/json' \
  -d '{}'
```

## Q47. How do you design for rack or availability-zone awareness?

**Answer:**

Assign node attributes representing failure domains and configure allocation awareness so that primary and replica copies are distributed across independent racks or zones.

Illustrative node configuration:

```yaml
node.attr.zone: zone-a
```

Illustrative cluster setting:

```json
{
  "cluster.routing.allocation.awareness.attributes": "zone"
}
```

Validate that the cluster has enough eligible nodes and replicas to satisfy the intended distribution.

## Q48. What happens if a node fails?

**Answer:**

The cluster detects the node loss. If a replica exists and can be allocated, Elasticsearch promotes a replica to primary and may create new replicas elsewhere. Recovery consumes network, disk I/O, and CPU.

A node failure can still cause temporary reduced redundancy or reduced capacity. Monitor recovery and avoid making multiple disruptive changes at once.

## Q49. How do you safely remove a node?

**Answer:**

1. Verify cluster health and remaining capacity.
2. Confirm replicas exist and are distributed correctly.
3. Use allocation filtering or the supported decommissioning workflow to move shards away.
4. Monitor shard relocation and recovery.
5. Confirm no shards remain on the target node.
6. Stop Elasticsearch and remove the node from discovery/configuration as appropriate.
7. Verify cluster health and workload after removal.

Do not simply shut down a data node without understanding its shard allocation and recovery impact.

## Q50. What is a coordinating node?

**Answer:**

A coordinating node receives client requests, distributes search or bulk work to relevant shards, gathers responses, and returns the result. Every Elasticsearch node can perform coordinating duties, but dedicated coordinating nodes may help isolate client traffic in larger clusters.

---

# 6. Indices, Shards, Replicas, and Mappings

## Q51. How do you choose the number of primary shards?

**Answer:**

Estimate daily data volume, retention, expected shard size, query patterns, and node capacity. Avoid blindly using a large shard count.

A practical design process:

1. Estimate compressed and indexed daily storage.
2. Choose a target shard size based on the workload and Elastic guidance.
3. Calculate the primary shard count.
4. Add replicas according to availability requirements.
5. Load-test ingestion and search.
6. Review shard size and count after real production measurements.

## Q52. How do you inspect indices?

**Answer:**

```bash
curl -k -u USER:PASSWORD \
  'https://localhost:9200/_cat/indices?v&s=index'

curl -k -u USER:PASSWORD \
  'https://localhost:9200/_cat/indices?v&bytes=gb'

curl -k -u USER:PASSWORD \
  'https://localhost:9200/_cat/shards?v'
```

## Q53. How do you inspect index settings and mappings?

**Answer:**

```bash
curl -k -u USER:PASSWORD \
  'https://localhost:9200/my-index/_settings?pretty'

curl -k -u USER:PASSWORD \
  'https://localhost:9200/my-index/_mapping?pretty'
```

## Q54. What is mapping explosion?

**Answer:**

Mapping explosion occurs when documents introduce a very large number of distinct fields, often because arbitrary JSON keys are mapped dynamically. It increases cluster-state size, memory use, and operational complexity.

Prevention:

- Use explicit templates.
- Normalize field names.
- Limit dynamic fields.
- Use `flattened` or other suitable field types for arbitrary key-value objects when appropriate.
- Review application payloads before indexing.

## Q55. What is a fielddata circuit breaker?

**Answer:**

It protects heap from excessive fielddata memory use, commonly associated with aggregations or sorting on analyzed text fields. Prefer keyword fields for aggregations and sorting unless a specific use case requires otherwise.

## Q56. How do you reindex data?

**Answer:**

The Reindex API copies documents from a source index to a destination index. It does not automatically copy every source setting or template.

Example:

```bash
curl -k -u USER:PASSWORD \
  -X POST 'https://localhost:9200/_reindex?wait_for_completion=false' \
  -H 'Content-Type: application/json' \
  -d '{
    "source": { "index": "logs-old" },
    "dest":   { "index": "logs-new" }
  }'
```

Check the returned task:

```bash
curl -k -u USER:PASSWORD \
  'https://localhost:9200/_tasks?actions=*reindex&detailed=true'
```

For a production migration, plan aliases, write cutover, validation, and rollback.

## Q57. What is an alias and why is it useful for zero-downtime reindexing?

**Answer:**

An alias provides a stable name that can point to an index. Applications can write to or read from the alias while the underlying index changes.

A typical migration:

1. Create a new index with corrected mappings.
2. Reindex historical documents.
3. Validate counts and sample queries.
4. Pause or dual-write new events as required by the migration design.
5. Atomically switch the alias.
6. Keep the old index until the rollback window expires.

## Q58. What is the difference between `refresh_interval` and `number_of_replicas`?

**Answer:**

`refresh_interval` controls how frequently newly indexed documents become searchable. `number_of_replicas` controls the number of replica copies per primary shard. They solve different problems: search visibility/throughput versus redundancy and search capacity.

---

# 7. Index Lifecycle Management and Data Retention

## Q59. What is Index Lifecycle Management (ILM)?

**Answer:**

ILM automates index lifecycle actions such as rollover, allocation or migration between tiers, and deletion.

Typical phases:

- **Hot:** Actively indexed and frequently searched.
- **Warm:** Less frequently updated and often searched.
- **Cold:** Rarely searched, lower-cost storage.
- **Frozen:** Very infrequently accessed data, depending on the deployment and supported features.
- **Delete:** Data is removed after the retention period.

Exact phase capabilities depend on Elastic version and licensing.

## Q60. Why is ILM important?

**Answer:**

Without lifecycle management, log indices can grow indefinitely, consume all disk space, and create operational incidents. ILM enforces retention and supports predictable storage planning.

## Q61. What is rollover?

**Answer:**

Rollover creates a new write index when configured conditions are met, such as maximum age, size, or document count. Rollover is commonly used with aliases or data streams.

## Q62. What is the difference between rollover and deletion?

**Answer:**

Rollover changes the active write target to a new backing index. Deletion removes data that has reached the retention boundary. Rollover does not itself enforce retention.

## Q63. How do you create a 30-day retention policy?

**Answer:**

The policy depends on whether the data uses a data stream or a rollover alias. The following is an illustrative ILM policy for a rollover-managed index:

```json
PUT _ilm/policy/logs-retention-30days
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_primary_shard_size": "50gb",
            "max_age": "1d"
          }
        }
      },
      "delete": {
        "min_age": "30d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}
```

The index template must also attach the policy and configure the rollover alias correctly. For data streams, use the appropriate data-stream template and lifecycle configuration.

Do not apply a policy to production indices until you have tested its rollover and deletion behavior.

## Q64. How do you verify ILM status?

**Answer:**

```bash
curl -k -u USER:PASSWORD \
  'https://localhost:9200/_ilm/status?pretty'

curl -k -u USER:PASSWORD \
  'https://localhost:9200/logs-*/_ilm/explain?pretty'
```

Inspect policy:

```bash
curl -k -u USER:PASSWORD \
  'https://localhost:9200/_ilm/policy/logs-retention-30days?pretty'
```

## Q65. What causes an ILM policy to get stuck?

**Answer:**

Common causes:

- Rollover alias missing or incorrect.
- Index template does not attach the policy.
- Shard allocation constraints cannot be satisfied.
- Disk watermarks prevent allocation.
- Node tier required by the policy is unavailable.
- Snapshot or other lifecycle action is failing.
- Policy configuration is incompatible with the index type.

Use `_ilm/explain`, cluster health, allocation explain, and Elasticsearch logs. Do not manually delete indices as the first response.

## Q66. How do you estimate storage for 30-day log retention?

**Answer:**

A basic estimate:

```text
Required primary storage =
    daily indexed primary data × retention days

Total shard storage =
    primary storage × (1 + replica count)

Provisioned capacity =
    total shard storage / target disk utilization
```

Example: if primary indexed data is 300 GB/day, retention is 30 days, and there is one replica:

```text
Primary data = 300 × 30 = 9,000 GB
Primary + one replica ≈ 18,000 GB
```

Then add headroom for merges, recovery, growth, snapshots, and operational watermarks. The actual ratio between raw log volume and indexed storage must be measured from representative data.

---

# 8. Logstash Architecture and Configuration

## Q67. Explain the Logstash pipeline.

**Answer:**

A Logstash pipeline has three main sections:

```text
input  ->  filter  ->  output
```

- **Input:** Receives events from Beats, Kafka, TCP, files, and other sources.
- **Filter:** Parses, enriches, mutates, and routes events.
- **Output:** Sends events to Elasticsearch, Kafka, files, and other destinations.

## Q68. What is a Logstash event?

**Answer:**

A Logstash event is a structured data object containing fields and metadata. Filters can modify the event before it reaches an output.

## Q69. Give an example Logstash pipeline using Beats input and Elasticsearch output.

**Answer:**

```ruby
input {
  beats {
    port => 5044
  }
}

filter {
  if [message] {
    mutate {
      strip => ["message"]
    }
  }
}

output {
  elasticsearch {
    hosts => ["https://es-01:9200", "https://es-02:9200"]
    index => "app-logs-%{+YYYY.MM.dd}"
    user => "${ES_USERNAME}"
    password => "${ES_PASSWORD}"
    ssl_enabled => true
    cacert => "/etc/logstash/certs/ca.crt"
  }
}
```

This is an illustrative configuration. Plugin options vary by installed plugin version; validate with the installed Logstash plugin documentation and test configuration before deployment.

## Q70. What is the purpose of the Grok filter?

**Answer:**

Grok parses unstructured text using reusable patterns and extracts structured fields.

Example:

```ruby
filter {
  grok {
    match => {
      "message" => "%{IP:client_ip} %{WORD:method} %{URIPATHPARAM:request} %{NUMBER:status:int} %{NUMBER:bytes:int}"
    }
    tag_on_failure => ["_grokparsefailure"]
  }
}
```

Monitor parsing failures. A pipeline that silently drops or misclassifies events is not healthy.

## Q71. What is the difference between Grok and Dissect?

**Answer:**

- Grok uses regular-expression-based patterns and is flexible for variable formats.
- Dissect uses delimiter-based extraction and is often faster for consistently structured logs.

Use Dissect when the format is stable and delimiter-based. Use Grok for more complex or variable patterns.

## Q72. What does the Date filter do?

**Answer:**

It parses a timestamp from the event and writes it to `@timestamp`, allowing events to be indexed and searched according to the original event time.

```ruby
filter {
  date {
    match => ["log_timestamp", "ISO8601"]
    target => "@timestamp"
  }
}
```

Incorrect time-zone handling can make logs appear in the wrong time window.

## Q73. What is a Logstash persistent queue?

**Answer:**

A persistent queue stores events on disk between inputs and filters/outputs, helping protect against process restarts and downstream interruptions. It is not a substitute for Kafka and must be sized and monitored.

Example settings:

```yaml
queue.type: persisted
queue.max_bytes: 8gb
path.queue: /var/lib/logstash/queue
```

## Q74. What is Logstash pipeline tuning?

**Answer:**

Tune based on measurement:

- `pipeline.workers`
- `pipeline.batch.size`
- `pipeline.batch.delay`
- persistent queue capacity
- JVM heap
- input/output plugin behavior
- Elasticsearch bulk response latency

Do not increase workers indefinitely. Excessive concurrency can increase contention and downstream pressure.

## Q75. How do you validate Logstash configuration?

**Answer:**

```bash
sudo -u logstash /usr/share/logstash/bin/logstash \
  --path.settings /etc/logstash \
  --config.test_and_exit \
  -f /etc/logstash/conf.d/
```

Then restart and inspect logs:

```bash
sudo systemctl restart logstash
sudo systemctl status logstash
sudo journalctl -u logstash -n 200 --no-pager
```

Exact command-line options can vary by package version.

## Q76. How do you monitor Logstash pipeline statistics?

**Answer:**

If the monitoring API is enabled:

```bash
curl -s http://127.0.0.1:9600/_node/stats/pipelines?pretty
```

Review events in/out, queue backpressure, worker utilization, and plugin-level metrics.

---

# 9. Beats and Elastic Agent

## Q77. What is Filebeat?

**Answer:**

Filebeat is a lightweight log shipper that reads log files, tracks file state, and forwards events to configured outputs such as Logstash or Kafka.

## Q78. What is the Filebeat registry?

**Answer:**

The registry stores state used by Filebeat to track files and offsets. It helps Filebeat resume reading after a restart without unnecessarily rereading all data.

Protect the registry directory and avoid deleting it as a routine troubleshooting step. Removing registry state can cause rereading or gaps depending on the input and file state.

## Q79. How do you test Filebeat configuration?

**Answer:**

```bash
sudo filebeat test config -e
sudo filebeat test output -e
sudo filebeat test modules
```

Inspect service:

```bash
sudo systemctl status filebeat
sudo journalctl -u filebeat -n 200 --no-pager
```

## Q80. Give an example Filebeat configuration that sends logs to Kafka.

**Answer:**

```yaml
filebeat.inputs:
  - type: filestream
    id: application-logs
    enabled: true
    paths:
      - /var/log/myapp/*.log
    fields:
      environment: production
      service_name: myapp
    fields_under_root: true

output.kafka:
  hosts:
    - "kafka-01:9092"
    - "kafka-02:9092"
    - "kafka-03:9092"
  topic: "app-logs"
  required_acks: 1
  compression: gzip

logging.level: info
```

This example omits TLS/SASL settings for readability. Production Kafka output must use the authentication and encryption configuration required by the Kafka cluster.

## Q81. How do you configure Filebeat to send to Logstash?

**Answer:**

```yaml
output.logstash:
  hosts: ["logstash-01:5044", "logstash-02:5044"]
  loadbalance: true
```

Configure TLS when the network is not fully trusted.

## Q82. What is a Filebeat module?

**Answer:**

A module provides prebuilt configuration for common log formats and services. It may include input configuration, ingest pipelines, and Kibana dashboards.

## Q83. What is the difference between `filestream` and the older `log` input?

**Answer:**

`filestream` is the modern Filebeat file input. New deployments should generally use it rather than creating new configurations around the deprecated legacy `log` input. Check migration guidance before changing existing production inputs.

## Q84. How do you prevent duplicate log ingestion?

**Answer:**

Review:

- Filebeat registry persistence.
- File rotation behavior.
- Input identity and file fingerprint settings.
- Container log rotation.
- Kafka delivery semantics.
- Logstash retries and acknowledgements.
- Elasticsearch document ID strategy.

Do not assume that enabling retries automatically prevents duplicates.

---

# 10. Kafka Integration and Buffering

## Q85. What is Kafka's role in an ELK architecture?

**Answer:**

Kafka provides a distributed event log between log shippers and processing consumers. It absorbs bursts, decouples systems, and allows consumers to resume processing after temporary outages.

## Q86. What is a Kafka topic?

**Answer:**

A topic is a named stream of records. Topics are divided into partitions, which provide parallelism and ordering within each partition.

## Q87. What is a Kafka partition?

**Answer:**

A partition is an ordered append-only log. Records within a partition have offsets. Ordering is guaranteed within a partition, not across all partitions in a topic.

## Q88. What is a consumer group?

**Answer:**

A consumer group is a set of consumers cooperating to process a topic. Each partition is assigned to one consumer within a group at a time.

A consumer group with more consumers than partitions will have idle consumers for that topic.

## Q89. How do you choose Kafka partition count?

**Answer:**

Consider:

- Required consumer parallelism.
- Expected throughput.
- Ordering requirements.
- Broker count and disk/network capacity.
- Future growth.
- Rebalancing and operational overhead.

More partitions are not automatically better. Partition count is a design choice that can be difficult to reverse cleanly.

## Q90. What is replication factor?

**Answer:**

Replication factor is the number of copies of each partition across brokers. A replication factor of three can tolerate broker failures if replicas are distributed correctly and the cluster has sufficient in-sync replicas.

## Q91. What are ISR and under-replicated partitions?

**Answer:**

ISR means in-sync replicas: replicas sufficiently caught up with the leader. Under-replicated partitions have fewer in-sync replicas than the configured replication factor.

Check:

```bash
kafka-topics.sh \
  --bootstrap-server kafka-01:9092 \
  --describe
```

## Q92. What is consumer lag?

**Answer:**

Consumer lag is the difference between the latest available offset and the consumer group's committed offset. Increasing lag indicates that consumers are not keeping up with producers or are temporarily unavailable.

```bash
kafka-consumer-groups.sh \
  --bootstrap-server kafka-01:9092 \
  --describe \
  --group logstash-consumer
```

## Q93. What is Kafka KRaft mode?

**Answer:**

KRaft is Kafka's metadata quorum architecture that removes the historical ZooKeeper dependency. KRaft clusters use controller roles and a metadata quorum.

The exact configuration depends on Kafka version and whether nodes are combined broker/controller nodes or separate roles. Do not copy a configuration from a different Kafka release.

## Q94. How do you design Kafka retention for log buffering?

**Answer:**

Retention must cover the maximum expected downstream outage plus recovery time and safety margin.

Estimate:

```text
Required Kafka storage =
    incoming bytes per second
    × outage duration in seconds
    × replication factor
    × safety factor
```

Account for compression, segment overhead, uneven partition distribution, and disk watermarks.

## Q95. What happens if Kafka disk becomes full?

**Answer:**

Kafka may stop accepting writes or become unhealthy, depending on the affected broker and filesystem. Producers may block, retry, or fail. Filebeat may accumulate local state or experience output failures.

Check:

```bash
df -hT
du -sh /var/lib/kafka/*
systemctl status kafka
```

Never manually delete Kafka partition directories to free space. Use supported retention and partition-management procedures.

## Q96. How do you handle Kafka consumer rebalancing?

**Answer:**

Investigate consumer restarts, session timeouts, heartbeat failures, processing delays, and partition assignment. Avoid slow synchronous processing in the consumer path. Tune settings only after identifying the cause.

## Q97. How should Filebeat, Kafka, and Logstash be monitored together?

**Answer:**

Monitor Filebeat output errors and publish rate, Kafka broker health and disk, topic throughput, consumer lag, Logstash input/output rates, and Elasticsearch indexing performance. Alert on sustained lag growth rather than a single transient sample.

---

# 11. Kibana Administration

## Q98. What is Kibana?

**Answer:**

Kibana is the web interface for exploring Elasticsearch data, building dashboards, managing data views, and using Elastic observability and security features.

## Q99. What is a data view?

**Answer:**

A data view identifies one or more indices, aliases, or data streams that Kibana can query. It may also define the timestamp field used for time-based analysis.

## Q100. What is Discover?

**Answer:**

Discover allows users to search and inspect documents, filter fields, select time ranges, and save searches.

## Q101. What is a dashboard?

**Answer:**

A dashboard combines visualizations and saved searches into one operational view. Production dashboards should answer specific operational questions rather than merely display many charts.

## Q102. How do you troubleshoot Kibana when it cannot connect to Elasticsearch?

**Answer:**

Check:

```bash
systemctl status kibana
journalctl -u kibana -n 200 --no-pager
```

Validate:

- `elasticsearch.hosts`
- TLS CA and certificate trust
- Service credentials or service-account token
- Network reachability
- Elasticsearch health
- Kibana and Elasticsearch version compatibility
- Proxy and load-balancer behavior

Test connectivity from the Kibana host:

```bash
curl -vk https://es-01:9200/
```

Do not leave certificate verification disabled as a permanent fix.

## Q103. How do you run multiple Kibana instances?

**Answer:**

Run multiple compatible Kibana instances behind a load balancer. Configure the same Elasticsearch cluster and appropriate encryption/session settings. Ensure instances use compatible configuration and version. Monitor each instance and the load balancer.

## Q104. What is a Kibana saved object?

**Answer:**

Saved objects include dashboards, visualizations, data views, searches, and related configuration. Export and import can be used to move supported objects between environments, but secrets and environment-specific settings may require separate handling.

---

# 12. Ingestion Pipelines, Parsing, and Data Quality

## Q105. Why should logs be structured?

**Answer:**

Structured logs make filtering, aggregation, correlation, alerting, and dashboards more reliable. JSON logs are generally easier to parse than arbitrary free text.

## Q106. What is ECS?

**Answer:**

Elastic Common Schema (ECS) is a common field naming and structure convention. It improves consistency across data sources and integrations.

Examples include:

- `@timestamp`
- `host.name`
- `service.name`
- `event.dataset`
- `log.level`
- `trace.id`
- `user.name`

## Q107. What is an Elasticsearch ingest pipeline?

**Answer:**

An ingest pipeline is a sequence of processors executed by Elasticsearch before indexing a document. It can parse, rename, enrich, or remove fields.

Example:

```json
PUT _ingest/pipeline/add-environment
{
  "description": "Add environment metadata",
  "processors": [
    {
      "set": {
        "field": "labels.environment",
        "value": "production",
        "override": false
      }
    }
  ]
}
```

## Q108. When should parsing happen in Filebeat, Logstash, or Elasticsearch?

**Answer:**

Choose the processing location based on complexity, ownership, throughput, reuse, and operational visibility.

- Filebeat processors: Lightweight source-side enrichment and filtering.
- Logstash: Complex parsing, routing, enrichment, and multi-destination processing.
- Elasticsearch ingest pipelines: Centralized server-side transformations close to indexing.

Avoid implementing the same parsing logic in multiple layers without a clear reason.

## Q109. How do you handle malformed events?

**Answer:**

Do not silently discard them. Add failure tags, route them to a quarantine/dead-letter path, monitor failure rates, and preserve enough original data for investigation.

## Q110. What is a dead-letter queue?

**Answer:**

A dead-letter queue stores events that cannot be processed or delivered normally, allowing operators to inspect and replay them. Logstash supports dead-letter queue functionality for specific failure types; it is not a universal automatic queue for every plugin error.

## Q111. How do you handle multiline logs?

**Answer:**

Prefer collecting multiline events at the source with Filebeat when possible. Configure multiline rules carefully so stack traces remain one event. Incorrect multiline configuration can merge unrelated records or split one exception into many events.

## Q112. Why is timestamp normalization important?

**Answer:**

Events may originate from systems in different time zones or with inconsistent timestamp formats. Normalize event time to a consistent representation, usually UTC, and preserve source timezone information when necessary.

---

# 13. Security, TLS, Authentication, and RBAC

## Q113. What security controls should be enabled in production?

**Answer:**

- TLS for HTTP and transport communication.
- Authentication for Elasticsearch and Kibana.
- Role-based access control.
- Least-privilege service accounts.
- Restricted network access.
- Protected secrets and certificate private keys.
- Audit logging where required.
- Secure backups and snapshot repositories.
- Regular patching and vulnerability review.

## Q114. What is the difference between HTTP TLS and transport TLS?

**Answer:**

- HTTP TLS protects REST API traffic, typically on port 9200.
- Transport TLS protects node-to-node communication, typically on port 9300.

Enabling one does not automatically mean the other is configured correctly.

## Q115. Why should the `elastic` superuser not be used by applications?

**Answer:**

It has broad privileges. Applications and shippers should use dedicated users, roles, API keys, or service credentials with only the permissions they require.

## Q116. What is RBAC?

**Answer:**

Role-Based Access Control assigns permissions through roles. Roles can restrict access by cluster privilege, index privilege, and other supported resource scopes.

## Q117. How do you troubleshoot certificate errors?

**Answer:**

Check:

1. Certificate validity dates.
2. Subject Alternative Name (SAN).
3. Certificate chain.
4. Trusted CA on the client.
5. File permissions.
6. Correct certificate configured for the service.
7. Hostname used by the client.

Useful commands:

```bash
openssl x509 -in server.crt -noout -subject -issuer -dates -ext subjectAltName

openssl s_client \
  -connect es-01:9200 \
  -servername es-01 \
  -showcerts
```

## Q118. How do you create a least-privilege Logstash role?

**Answer:**

Create a role that grants only the required index privileges for the intended index pattern, such as creating documents and managing the required template or pipeline if necessary. Separate administrative permissions from routine ingestion permissions.

The exact privileges depend on the Logstash output plugin behavior, index creation strategy, and Elastic version. Test the role in a non-production environment.

## Q119. What is the risk of exposing Elasticsearch port 9200?

**Answer:**

An exposed REST API may allow unauthorized users to read, modify, or delete data, change cluster settings, or consume resources. Restrict it with network controls, authentication, TLS, and least privilege.

## Q120. How should secrets be managed?

**Answer:**

Use a secure secret manager or the supported Logstash keystore / Elastic secure settings mechanism. Do not commit credentials to Git, place passwords in world-readable configuration files, or print secrets in pipeline logs.

---

# 14. Monitoring and Observability

## Q121. What should be monitored in Elasticsearch?

**Answer:**

At minimum:

- Cluster health.
- Node availability.
- JVM heap and garbage collection.
- CPU and memory.
- Disk usage and I/O latency.
- Shard count and unassigned shards.
- Indexing and search latency.
- Thread-pool queues and rejections.
- Circuit-breaker trips.
- Recovery and relocation activity.
- Snapshot status.
- ILM failures.

## Q122. What do green, yellow, and red cluster health mean?

**Answer:**

- **Green:** All primary and replica shards are allocated.
- **Yellow:** All primary shards are allocated, but one or more replicas are unassigned.
- **Red:** At least one primary shard is unassigned; some data may be unavailable.

Yellow is not always an emergency, but it must be understood and resolved according to the cluster's redundancy requirements.

## Q123. How do you check cluster health?

**Answer:**

```bash
curl -k -u USER:PASSWORD \
  'https://localhost:9200/_cluster/health?pretty'

curl -k -u USER:PASSWORD \
  'https://localhost:9200/_cat/nodes?v'

curl -k -u USER:PASSWORD \
  'https://localhost:9200/_cat/shards?v'
```

## Q124. How do you monitor JVM heap?

**Answer:**

```bash
curl -k -u USER:PASSWORD \
  'https://localhost:9200/_nodes/stats/jvm?pretty'
```

Sustained high heap usage, frequent long garbage collection, and memory pressure require investigation. A single high heap reading is not enough to diagnose the problem.

## Q125. What are Elasticsearch circuit breakers?

**Answer:**

Circuit breakers prevent operations from consuming excessive memory. When limits are exceeded, Elasticsearch rejects requests rather than risking an out-of-memory failure.

Investigate the query, aggregation, fielddata, request size, and node memory pressure that triggered the breaker.

## Q126. What is a thread pool rejection?

**Answer:**

A rejection occurs when a thread pool cannot accept more work because its queue or capacity is exhausted. It often indicates overload or an inefficient workload.

Check:

```bash
curl -k -u USER:PASSWORD \
  'https://localhost:9200/_nodes/stats/thread_pool?pretty'
```

Do not simply increase thread-pool queue sizes without understanding the workload and memory implications.

## Q127. What should be monitored in Logstash?

**Answer:**

- Events received and emitted.
- Input/output throughput.
- Pipeline worker utilization.
- Queue utilization and queue growth.
- Persistent queue disk usage.
- Plugin errors and retries.
- JVM heap and garbage collection.
- API health and process restarts.

## Q128. What should be monitored in Kafka?

**Answer:**

- Broker availability.
- Controller/quorum health in KRaft.
- Under-replicated partitions.
- Offline partitions.
- ISR shrink/expand events.
- Disk utilization and I/O.
- Network throughput.
- Request latency.
- Consumer lag.
- Produce/fetch errors.

## Q129. What alerts are essential for an ELK production environment?

**Answer:**

Examples:

| Alert | Why it matters |
|---|---|
| Elasticsearch cluster red | Primary data may be unavailable |
| Elasticsearch disk above critical threshold | Indexing/allocation can be blocked |
| Unassigned primary shards | Data availability risk |
| JVM pressure sustained | Performance and stability risk |
| Logstash output errors | Events may stop reaching Elasticsearch |
| Kafka consumer lag rising | Ingestion pipeline is falling behind |
| Kafka under-replicated partitions | Reduced durability |
| Filebeat output failures | Source events are not being delivered |
| ILM errors | Retention and rollover may fail |
| Snapshot failure | Recovery objective at risk |

---

# 15. Performance and Capacity Planning

## Q130. What factors affect Elasticsearch indexing performance?

**Answer:**

- Document size and structure.
- Number and size of primary shards.
- Refresh interval.
- Replica count.
- Bulk request size.
- Disk throughput and latency.
- JVM heap and garbage collection.
- CPU availability.
- Mapping complexity.
- Concurrent search load.
- Merge activity.

## Q131. Why use the Bulk API?

**Answer:**

The Bulk API sends multiple indexing operations in one request, reducing HTTP overhead and improving throughput. Bulk size should be benchmarked; oversized requests can increase memory pressure and latency.

## Q132. How do you tune bulk indexing?

**Answer:**

1. Start with a moderate bulk size.
2. Measure indexing throughput and latency.
3. Increase gradually while monitoring heap and rejections.
4. Tune concurrent workers.
5. Monitor disk I/O and merge pressure.
6. Stop increasing when throughput plateaus or tail latency worsens.

## Q133. Why can too many shards be harmful?

**Answer:**

Every shard has overhead: metadata, file handles, memory, and coordination. Too many small shards can increase cluster-state size and reduce efficiency.

## Q134. What is the disk watermark mechanism?

**Answer:**

Elasticsearch uses disk watermarks to manage shard allocation and protect nodes from running out of disk. Low, high, and flood-stage thresholds influence allocation and may cause indices to become read-only at flood stage.

Check:

```bash
curl -k -u USER:PASSWORD \
  'https://localhost:9200/_cluster/settings?include_defaults=true&pretty'
```

Never disable disk protections as a substitute for fixing capacity problems.

## Q135. How do you troubleshoot slow searches?

**Answer:**

- Identify the slow query and time range.
- Check shard count and data volume.
- Inspect query and aggregation complexity.
- Review field mappings.
- Check node CPU, heap, and I/O.
- Inspect thread-pool queues and rejections.
- Use the Profile API selectively.
- Review slow logs.
- Avoid wildcard-heavy or high-cardinality aggregations where possible.

## Q136. How do you estimate daily storage?

**Answer:**

Measure real indexed storage over several representative days.

```text
Daily primary growth =
    increase in primary store size over one day

Retention primary storage =
    daily primary growth × retention days

Replica storage =
    retention primary storage × replica count

Required capacity =
    (primary + replica storage) / target utilization
```

Include growth, temporary recovery/merge requirements, and snapshots separately.

## Q137. What is the filesystem cache's role?

**Answer:**

Lucene relies heavily on the operating system filesystem cache for efficient search. Giving all RAM to the JVM can harm search performance. Leave sufficient memory for the OS cache.

## Q138. What is hot-warm-cold architecture?

**Answer:**

It separates data by access and performance requirements:

- Hot nodes: recent, actively indexed data on fast storage.
- Warm nodes: older, less frequently updated data.
- Cold nodes: infrequently accessed data on lower-cost storage.

Tiering is useful only when the operational and cost benefits justify the added complexity.

---

# 16. Backup, Restore, Upgrade, and Disaster Recovery

## Q139. How do you back up Elasticsearch?

**Answer:**

Use the Elasticsearch Snapshot and Restore API with a supported snapshot repository. Do not back up a running cluster by copying its data directory.

Snapshots are incremental and store index data and cluster metadata according to supported snapshot behavior.

## Q140. What is a snapshot repository?

**Answer:**

A snapshot repository is a registered storage location used by Elasticsearch for snapshots. It may be a shared filesystem or a supported object-storage repository, depending on the deployment and license/version.

## Q141. How do you register a filesystem snapshot repository?

**Answer:**

The filesystem path must be configured on every relevant node and included in `path.repo`. Then register it:

```json
PUT _snapshot/production_fs
{
  "type": "fs",
  "settings": {
    "location": "/mnt/es-snapshots",
    "compress": true
  }
}
```

The directory must be mounted and accessible with correct permissions on all nodes that need it.

## Q142. How do you create a snapshot?

**Answer:**

```bash
curl -k -u USER:PASSWORD \
  -X PUT 'https://localhost:9200/_snapshot/production_fs/snapshot-2026-12-13?wait_for_completion=true' \
  -H 'Content-Type: application/json' \
  -d '{
    "indices": "logs-*",
    "ignore_unavailable": true,
    "include_global_state": false
  }'
```

For production, automate snapshots and verify completion and restoreability.

## Q143. How do you restore a snapshot?

**Answer:**

```bash
curl -k -u USER:PASSWORD \
  -X POST 'https://localhost:9200/_snapshot/production_fs/snapshot-2026-12-13/_restore' \
  -H 'Content-Type: application/json' \
  -d '{
    "indices": "logs-*",
    "ignore_unavailable": true,
    "include_global_state": false
  }'
```

A restore may require closing or renaming conflicting indices. Test the exact recovery procedure before an incident.

## Q144. Why is copying Elasticsearch's data directory not a valid backup?

**Answer:**

A live data directory contains Lucene and translog state that must be managed consistently. Copying it while Elasticsearch is running can produce an inconsistent or unusable backup. Use snapshots.

## Q145. How do you upgrade Elasticsearch safely?

**Answer:**

1. Read the version-specific upgrade path and breaking changes.
2. Verify plugin compatibility.
3. Take and validate snapshots.
4. Check cluster health and resolve existing problems.
5. Review deprecated settings and APIs.
6. Upgrade one node at a time using the supported rolling procedure, where allowed.
7. Monitor shard recovery and cluster health after each node.
8. Upgrade Kibana and other components according to compatibility requirements.
9. Validate ingestion, search, dashboards, and snapshots.

Never assume that any two arbitrary versions can be upgraded directly.

## Q146. What is a disaster recovery plan for ELK?

**Answer:**

A DR plan defines:

- Recovery Point Objective (RPO).
- Recovery Time Objective (RTO).
- Snapshot frequency and retention.
- Off-site or cross-region snapshot storage.
- Configuration and certificate backup.
- Kafka recovery and retention strategy.
- Rebuild procedure for Elasticsearch, Logstash, Kibana, and agents.
- DNS/load-balancer changes.
- Restore validation and ownership.

A backup is not a DR plan until restore has been tested.

---

# 17. Docker, Kubernetes, and CI/CD Integration

## Q147. How do you collect Docker container logs?

**Answer:**

Use the container runtime's supported logging path or an agent configured to collect container logs. Ensure the log source, rotation behavior, metadata enrichment, and container lifecycle are handled correctly.

Avoid relying on fragile container IDs as the only service identity.

## Q148. How do you collect Kubernetes logs?

**Answer:**

A node-level DaemonSet commonly collects container logs from each worker node and enriches events with Kubernetes metadata such as namespace, pod, container, and labels.

Validate:

- Host log path access.
- RBAC permissions for metadata enrichment.
- Tolerations and node selectors.
- Resource requests and limits.
- Log rotation handling.
- Exclusion rules to avoid collecting the collector's own logs recursively.

## Q149. What is the difference between deploying Filebeat as a DaemonSet and a Deployment?

**Answer:**

A DaemonSet runs a pod on each eligible node and is commonly used for node-local log collection. A Deployment runs a specified number of replicas and is more suitable for centralized services or collectors that do not need one instance per node.

## Q150. How do you send application logs from Kubernetes to Kafka?

**Answer:**

A common architecture is:

```text
Kubernetes Nodes
    |
    v
Filebeat / Elastic Agent DaemonSet
    |
    v
Kafka Topics
    |
    v
Logstash Consumers
    |
    v
Elasticsearch
```

Configure topic routing, metadata, TLS/SASL, resource limits, and buffering. Test behavior during broker and consumer outages.

## Q151. How do you deploy Logstash with high availability?

**Answer:**

Run multiple Logstash instances, distribute traffic or Kafka partitions across them, and monitor consumer lag and output errors. For Kafka input, use a shared consumer group where appropriate. Ensure the number of partitions supports the intended consumer parallelism.

## Q152. How should ELK configuration be managed in Git?

**Answer:**

Version-control:

- Elasticsearch templates and ILM policies.
- Logstash pipelines.
- Filebeat configurations.
- Kibana saved objects where appropriate.
- Monitoring rules and dashboards.
- Deployment manifests and automation.

Keep secrets out of Git. Use review, validation, staged rollout, and rollback procedures.

## Q153. What should a CI/CD pipeline validate before deploying a Logstash change?

**Answer:**

- Syntax validation.
- Plugin compatibility.
- Test events for expected parsing.
- Failure-path behavior.
- Secrets and certificate references.
- Index naming and mapping compatibility.
- Performance impact where relevant.
- Staging deployment and smoke tests.

---

# 18. Troubleshooting Methodology and Commands

## Q154. What is your general troubleshooting approach?

**Answer:**

Use a layered approach:

1. Define the symptom and business impact.
2. Determine when it started and what changed.
3. Identify the affected pipeline stage.
4. Check service health and logs.
5. Check network and DNS.
6. Check resource saturation.
7. Check queue depth and backpressure.
8. Form one hypothesis at a time.
9. Apply the smallest safe change.
10. Verify recovery with metrics and test events.
11. Document root cause and prevention.

## Q155. What commands do you use to inspect Elasticsearch?

**Answer:**

```bash
# Cluster health
curl -k -u USER:PASSWORD \
  'https://localhost:9200/_cluster/health?pretty'

# Nodes
curl -k -u USER:PASSWORD \
  'https://localhost:9200/_cat/nodes?v'

# Indices
curl -k -u USER:PASSWORD \
  'https://localhost:9200/_cat/indices?v'

# Shards
curl -k -u USER:PASSWORD \
  'https://localhost:9200/_cat/shards?v'

# Pending tasks
curl -k -u USER:PASSWORD \
  'https://localhost:9200/_cluster/pending_tasks?pretty'

# Node statistics
curl -k -u USER:PASSWORD \
  'https://localhost:9200/_nodes/stats?pretty'
```

## Q156. How do you inspect Elasticsearch allocation problems?

**Answer:**

```bash
curl -k -u USER:PASSWORD \
  -X POST 'https://localhost:9200/_cluster/allocation/explain?pretty' \
  -H 'Content-Type: application/json' \
  -d '{}'
```

Then inspect disk watermarks, node roles, awareness attributes, allocation filters, and available capacity.

## Q157. How do you inspect Logstash?

**Answer:**

```bash
systemctl status logstash
journalctl -u logstash -f
journalctl -u logstash -n 300 --no-pager
ss -lntp | grep -E '5044|9600'
curl -s http://127.0.0.1:9600/_node/stats?pretty
```

## Q158. How do you inspect Filebeat?

**Answer:**

```bash
systemctl status filebeat
journalctl -u filebeat -n 200 --no-pager
filebeat test config -e
filebeat test output -e
```

## Q159. How do you inspect Kafka?

**Answer:**

```bash
kafka-topics.sh \
  --bootstrap-server kafka-01:9092 \
  --list

kafka-topics.sh \
  --bootstrap-server kafka-01:9092 \
  --describe \
  --topic app-logs

kafka-consumer-groups.sh \
  --bootstrap-server kafka-01:9092 \
  --describe \
  --group logstash-consumer
```

## Q160. What Linux commands help investigate performance?

**Answer:**

```bash
uptime
top
free -h
vmstat 1 5
iostat -xz 1 5
df -hT
df -i
du -xhd1 /var/lib
ss -s
ss -lntp
journalctl -p warning -n 200 --no-pager
dmesg -T | tail -100
```

## Q161. How do you investigate DNS and network problems?

**Answer:**

```bash
getent hosts es-01
getent hosts kafka-01
nc -vz es-01 9200
nc -vz es-01 9300
nc -vz kafka-01 9092
openssl s_client -connect es-01:9200 -servername es-01
```

Check routing, firewall rules, certificates, DNS records, and whether the service is listening on the expected interface.

## Q162. How do you distinguish a service issue from a network issue?

**Answer:**

Check the service locally first, then test from the remote client. If local API access works but remote access fails, inspect routing, firewall, DNS, load balancer, TLS hostname validation, and bind addresses. If local access fails too, inspect service state, logs, configuration, and local resource pressure.

---

# 19. Senior / Expert Interview Questions

## Q163. How would you design an enterprise log platform for thousands of servers?

**Answer:**

Start with requirements: events per second, average event size, peak multiplier, retention, search latency, availability, compliance, and RPO/RTO.

Then design:

- Source agents with controlled configuration.
- Kafka for durable buffering and decoupling if justified.
- Multiple Logstash consumers with partition-aware parallelism.
- Elasticsearch nodes separated by role/tier where scale requires it.
- Lifecycle policies and templates.
- Kibana behind a load balancer.
- TLS, RBAC, secret management, and network segmentation.
- End-to-end monitoring and tested recovery procedures.

Load-test using representative data before finalizing capacity.

## Q164. How do you calculate ingestion throughput?

**Answer:**

Measure event rate and average serialized event size:

```text
Raw throughput (bytes/sec) =
    events/sec × average event bytes

Daily raw volume =
    bytes/sec × 86,400
```

Then measure compression and Elasticsearch indexed-size ratios using real data. Do not use a generic compression ratio as a guaranteed capacity figure.

## Q165. How would you design a pipeline for bursty log traffic?

**Answer:**

Use source-side buffering where appropriate, Kafka with sufficient retention and partition capacity, multiple consumers, and Elasticsearch capacity for catch-up. Define acceptable lag and alert thresholds. Test the system with realistic burst patterns and downstream outages.

## Q166. How do you prevent data loss during maintenance?

**Answer:**

- Confirm Kafka retention covers the maintenance window plus recovery.
- Verify replication and ISR health.
- Stop or drain consumers gracefully.
- Avoid deleting Filebeat registry state.
- Verify Logstash queues and in-flight work.
- Perform Elasticsearch maintenance using supported procedures.
- Resume consumers and verify lag returns to normal.
- Compare event counts or known test events end-to-end.

## Q167. How do you investigate an indexing throughput drop?

**Answer:**

Compare event rates at Filebeat, Kafka producer, Kafka consumer, Logstash input/output, and Elasticsearch. Check consumer lag, output retries, bulk rejections, disk latency, JVM pressure, shard count, and merge activity. Identify the first stage where throughput diverges.

## Q168. How do you handle a mapping conflict?

**Answer:**

Find the conflicting field and documents, determine the correct data type, and correct the template or pipeline for future indices. Existing field types generally cannot be changed in place; create a new index with the correct mapping and reindex or roll over using a planned migration.

## Q169. How do you prevent accidental deletion of important logs?

**Answer:**

Use least privilege, restrict destructive APIs, separate administrative credentials, validate ILM policies, snapshot critical data, and require change review for retention changes. Monitor deletion and lifecycle actions.

## Q170. How would you troubleshoot intermittent missing logs?

**Answer:**

Trace a test event with a unique ID through every layer. Check source file generation, rotation, Filebeat harvesting and registry, Kafka produce acknowledgements, topic offsets, consumer lag, Logstash filters and routing, Elasticsearch output responses, index naming, timestamp range, and Kibana filters. Determine whether the event is lost, delayed, rejected, or simply not visible in the selected time range.

## Q171. What is the difference between availability and durability in a log platform?

**Answer:**

Availability is the ability to accept and serve requests. Durability is the ability to preserve acknowledged data. Replicas, Kafka acknowledgements, snapshots, and failure-domain design contribute differently to these goals. A highly available API does not guarantee that every event is durably stored.

## Q172. How do you design multi-environment separation?

**Answer:**

Use clear separation for production, staging, and development through distinct clusters or carefully designed data and security boundaries. Define index naming, access roles, retention, resource quotas, and dashboards consistently. Do not rely only on a naming prefix for security isolation.

## Q173. How do you plan an Elasticsearch cluster expansion?

**Answer:**

Check current bottlenecks, shard allocation, tier roles, disk and network capacity, and expected data growth. Add nodes with correct roles and attributes, verify discovery and TLS, allow shard relocation to complete, then evaluate whether the bottleneck improved. Adding nodes does not automatically solve a mapping, query, or ingestion bottleneck.

---

# 20. Real-World Production Scenarios

Each scenario should be answered using: **symptom → impact → evidence → root cause → safe remediation → verification → prevention**.

## Scenario 1 — Elasticsearch cluster turns red

**Symptom:** Kibana shows errors and cluster health is red.

**Investigation:**

```bash
curl -k -u USER:PASSWORD \
  'https://localhost:9200/_cluster/health?pretty'

curl -k -u USER:PASSWORD \
  'https://localhost:9200/_cat/shards?v'

curl -k -u USER:PASSWORD \
  -X POST 'https://localhost:9200/_cluster/allocation/explain?pretty' \
  -H 'Content-Type: application/json' \
  -d '{}'
```

**Possible causes:**

- A primary shard is unavailable.
- A data node is down.
- Disk watermark prevents allocation.
- Allocation filters or awareness rules cannot be satisfied.
- Storage failure or corrupted node data.

**Resolution:**

1. Identify affected primary shards.
2. Check node availability and disk.
3. Restore the failed node or resolve allocation constraints.
4. Allow replica promotion/recovery.
5. Restore from snapshot only if the data cannot be recovered through normal cluster recovery.

**Verification:** Cluster returns to green or the remaining yellow state is understood and documented; critical indices are searchable.

**Prevention:** Monitor unassigned primaries, disk, node health, and snapshots.

## Scenario 2 — Elasticsearch disk reaches flood-stage watermark

**Symptom:** Indices become read-only or indexing stops.

**Investigation:**

```bash
df -hT
curl -k -u USER:PASSWORD \
  'https://localhost:9200/_cat/allocation?v'
curl -k -u USER:PASSWORD \
  'https://localhost:9200/_cat/indices?v&bytes=gb'
```

**Possible causes:** Retention policy failure, ingestion growth, undersized disks, shard imbalance, or snapshots stored on the same filesystem.

**Resolution:**

1. Identify the filesystem and indices consuming space.
2. Check ILM status and retention.
3. Expand storage or safely remove data that is confirmed eligible for deletion.
4. Allow watermarks and allocation to recover.
5. Remove a read-only block only after the disk condition is resolved and according to the applicable version behavior.

Example API for a confirmed recovered index:

```bash
curl -k -u USER:PASSWORD \
  -X PUT 'https://localhost:9200/logs-*/_settings' \
  -H 'Content-Type: application/json' \
  -d '{"index.blocks.read_only_allow_delete": null}'
```

**Verification:** Disk is below the relevant thresholds and new test documents can be indexed.

**Prevention:** Capacity alerts, ILM monitoring, growth forecasting, and disk headroom.

## Scenario 3 — Kafka consumer lag grows continuously

**Symptom:** Kafka receives logs, but Elasticsearch data is delayed.

**Investigation:**

```bash
kafka-consumer-groups.sh \
  --bootstrap-server kafka-01:9092 \
  --describe \
  --group logstash-consumer
```

Check Logstash pipeline stats and Elasticsearch write rejections.

**Possible causes:**

- Logstash instances are down.
- Too few topic partitions for desired parallelism.
- Elasticsearch is slow or rejecting bulk writes.
- Logstash filters are CPU-intensive.
- Network bottleneck.
- Consumer group repeatedly rebalances.

**Resolution:** Restore failed consumers, fix downstream errors, tune pipeline workers and batch sizes based on measurements, and add consumer capacity only when partitions and downstream capacity allow it.

**Verification:** Lag decreases over time and event rates converge.

**Prevention:** Alert on sustained lag growth and regularly test catch-up capacity.

## Scenario 4 — Filebeat cannot connect to Kafka

**Symptom:** Filebeat logs show Kafka output errors.

**Investigation:**

```bash
systemctl status filebeat
journalctl -u filebeat -n 200 --no-pager
filebeat test output -e
nc -vz kafka-01 9092
```

**Possible causes:** DNS failure, firewall, incorrect bootstrap address, TLS/SASL mismatch, broker listener advertisement issue, or broker outage.

**Resolution:** Validate DNS and route, inspect Kafka listener configuration, confirm certificate trust and credentials, and test from the Filebeat host.

**Verification:** Filebeat output test succeeds and Kafka topic offsets advance.

**Prevention:** Configuration validation, certificate-expiry alerts, and broker endpoint monitoring.

## Scenario 5 — Logstash is running but no new data reaches Elasticsearch

**Symptom:** systemd reports Logstash active, but Elasticsearch indices stop growing.

**Investigation:**

```bash
curl -s http://127.0.0.1:9600/_node/stats/pipelines?pretty
journalctl -u logstash -n 300 --no-pager
```

Check Kafka lag, pipeline events in/out, output plugin errors, and Elasticsearch health.

**Possible causes:** Pipeline disabled, input consumer issue, filter drops, output authentication failure, TLS failure, or Elasticsearch rejection.

**Resolution:** Find the first pipeline stage where event flow stops. Fix the specific input/filter/output issue and test with a known event.

**Verification:** Events-in and events-out rise as expected, Kafka lag falls, and a known event is searchable.

**Prevention:** End-to-end synthetic log monitoring.

## Scenario 6 — Kibana returns 503 or cannot connect to Elasticsearch

**Symptom:** Kibana UI is unavailable.

**Investigation:**

```bash
systemctl status kibana
journalctl -u kibana -n 200 --no-pager
curl -vk https://es-01:9200/
```

**Possible causes:** Elasticsearch outage, wrong URL, expired CA/certificate, authentication failure, version mismatch, or load-balancer issue.

**Resolution:** Restore Elasticsearch connectivity, correct TLS/authentication configuration, and verify Kibana's service credentials.

**Verification:** Kibana status endpoint and UI become healthy; Discover can query a known data view.

**Prevention:** Monitor Kibana and Elasticsearch separately and alert on certificate expiry.

## Scenario 7 — Elasticsearch heap remains above 85%

**Symptom:** High search latency, long garbage collection, or circuit-breaker errors.

**Investigation:**

```bash
curl -k -u USER:PASSWORD \
  'https://localhost:9200/_nodes/stats/jvm,indices,breaker?pretty'
```

Check shard count, fielddata, aggregations, query patterns, and heap trends.

**Possible causes:** Too many shards, high-cardinality aggregations, expensive queries, mapping explosion, or undersized heap relative to workload.

**Resolution:** Fix inefficient queries and mappings, reduce unnecessary shards, review fielddata usage, and resize nodes only after profiling.

**Verification:** Heap stabilizes, GC pauses decrease, and latency/rejections improve.

**Prevention:** Capacity planning, query review, shard governance, and heap alerts.

## Scenario 8 — ILM does not delete indices older than 30 days

**Symptom:** Old log indices remain and storage grows.

**Investigation:**

```bash
curl -k -u USER:PASSWORD \
  'https://localhost:9200/_ilm/status?pretty'

curl -k -u USER:PASSWORD \
  'https://localhost:9200/logs-*/_ilm/explain?pretty'
```

**Possible causes:** Policy not attached, rollover not configured, policy stuck in a phase, wrong age semantics, or allocation action blocked.

**Resolution:** Correct the template/policy relationship, resolve the blocked action, and test with a non-production index. Do not mass-delete indices until retention scope is confirmed.

**Verification:** New indices follow the policy and eligible old indices are deleted as expected.

**Prevention:** Alert on ILM errors and report oldest index age.

## Scenario 9 — Logs appear in Kibana under the wrong date

**Symptom:** Events are missing from the expected time range.

**Investigation:** Inspect raw event timestamp, `@timestamp`, timezone, Filebeat parsing, Logstash date filter, and Kibana time picker.

**Possible causes:** Local time treated as UTC, incorrect date pattern, timestamp parsed twice, or event time versus ingestion time confusion.

**Resolution:** Normalize timestamps at a clearly defined processing layer and preserve original timestamp when required.

**Verification:** Search a known event in UTC and compare with source-system time.

**Prevention:** Standard timestamp format and test fixtures for every log source.

## Scenario 10 — Mapping conflict stops indexing

**Symptom:** Logstash receives Elasticsearch errors such as a field type conflict.

**Investigation:** Inspect rejected document, index mapping, templates, and source variants.

**Possible causes:** A field is a string in one application version and numeric in another, or dynamic mapping inferred an incorrect type.

**Resolution:** Normalize the field in the pipeline and create a new index with the correct mapping. Reindex only when required and with a migration plan.

**Verification:** New documents index successfully and aggregations return correct types.

**Prevention:** ECS conventions, explicit templates, and schema validation.

## Scenario 11 — Elasticsearch node repeatedly restarts

**Symptom:** A node exits and systemd restarts it repeatedly.

**Investigation:**

```bash
systemctl status elasticsearch
journalctl -u elasticsearch -n 300 --no-pager
dmesg -T | grep -i -E 'oom|killed process'
free -h
df -hT
```

**Possible causes:** OOM killer, disk full, invalid configuration, incompatible plugin, permission issue, or corrupted/missing mount.

**Resolution:** Identify the fatal error first. Correct the resource or configuration problem. Do not delete the data directory as a troubleshooting shortcut.

**Verification:** Service remains stable and rejoins the cluster; shard recovery completes.

**Prevention:** Resource monitoring, configuration validation, and controlled upgrades.

## Scenario 12 — Kafka broker has under-replicated partitions

**Symptom:** Kafka reports under-replicated partitions and reduced durability.

**Investigation:** Check broker status, ISR, disk, network, controller quorum, and broker logs.

```bash
kafka-topics.sh --bootstrap-server kafka-01:9092 --describe
```

**Possible causes:** Broker outage, slow disk, network partition, overloaded broker, or replica fetch lag.

**Resolution:** Restore broker connectivity and capacity; allow replicas to catch up. Avoid changing replication settings just to silence the alert.

**Verification:** ISR returns to expected size and under-replicated partition count becomes zero.

**Prevention:** Broker health alerts, capacity headroom, and failure-domain design.

## Scenario 13 — Search latency increases after adding shards

**Symptom:** Queries become slower after a shard-count change.

**Investigation:** Compare shard count, query fan-out, CPU, heap, search thread pools, and per-shard latency.

**Possible causes:** Too many small shards, additional coordination, cache pressure, or uneven shard distribution.

**Resolution:** Revisit index design, rollover size, shard count, and query patterns. Reindex only if a structural change is needed.

**Verification:** Benchmark representative searches and compare p95/p99 latency.

**Prevention:** Capacity tests and shard-size governance.

## Scenario 14 — Filebeat sends duplicate events after restart

**Symptom:** The same log lines appear multiple times.

**Investigation:** Review registry persistence, file identity/fingerprint, rotation, container log behavior, and Kafka/Logstash retry semantics.

**Possible causes:** Registry directory lost or reset, file rotation edge case, or at-least-once retry behavior.

**Resolution:** Restore persistent registry storage and correct file identity/rotation configuration. Use stable event IDs or deterministic document IDs only when the semantics are appropriate.

**Verification:** Restart Filebeat during a controlled test and compare event IDs/counts.

**Prevention:** Persist registry state and test rotation/restart scenarios.

## Scenario 15 — Elasticsearch indexing stops after a certificate renewal

**Symptom:** Logstash output fails TLS verification after certificates are replaced.

**Investigation:**

```bash
openssl s_client -connect es-01:9200 -servername es-01 -showcerts
openssl x509 -in /path/to/ca.crt -noout -subject -issuer -dates
```

Check CA chain, SAN, expiry, trust-store path, and permissions on every Logstash node.

**Possible causes:** Wrong CA, incomplete chain, hostname mismatch, or only some pipeline nodes received the updated certificate.

**Resolution:** Deploy the correct trusted CA and certificate chain consistently; reload/restart only as required.

**Verification:** Test TLS from every Logstash host and confirm output events are accepted.

**Prevention:** Certificate inventory, expiry alerts, and renewal runbooks.

## Scenario 16 — Kafka is healthy but Logstash cannot keep up

**Symptom:** Consumer lag increases while brokers are healthy.

**Investigation:** Check Logstash CPU, heap, pipeline workers, batch size, filter cost, output latency, and Kafka partition assignment.

**Possible causes:** Grok-heavy parsing, insufficient consumer instances, low partition count, or slow Elasticsearch output.

**Resolution:** Profile filters, optimize parsing, tune workers/batches carefully, and add consumers only when partitions and Elasticsearch capacity support them.

**Verification:** Throughput exceeds incoming rate long enough to clear backlog without causing Elasticsearch overload.

**Prevention:** Load testing and separate monitoring for each pipeline stage.

## Scenario 17 — Snapshot job reports success but restore fails

**Symptom:** A snapshot exists but cannot be restored as expected.

**Investigation:** Inspect snapshot state, repository accessibility, index selection, version compatibility, and restore errors.

```bash
curl -k -u USER:PASSWORD \
  'https://localhost:9200/_snapshot/production_fs/_all?pretty'
```

**Possible causes:** Incomplete snapshot, repository permission or mount issue, incompatible restore target, or missing required repository data.

**Resolution:** Correct repository access and follow supported restore compatibility rules. Restore into an isolated test cluster first.

**Verification:** Open restored indices and validate document counts and representative queries.

**Prevention:** Scheduled restore tests, not just snapshot-success alerts.

## Scenario 18 — Log volume suddenly increases tenfold

**Symptom:** Kafka disk, Elasticsearch storage, or indexing load rises sharply.

**Investigation:** Compare source host/service rates, top loggers, message patterns, deployment changes, and duplicate event rates.

**Possible causes:** Debug logging enabled, exception loop, retry storm, duplicate collection, or a noisy service.

**Resolution:** Identify the source, correct logging level or loop, and apply carefully scoped filtering only if business/compliance requirements allow it. Preserve important error events.

**Verification:** Ingestion returns to baseline and no critical event class is lost.

**Prevention:** Per-service volume baselines, anomaly alerts, and log-level change controls.

---

# 21. Production Best Practices

## Architecture

- Separate collection, buffering, processing, storage, and visualization responsibilities.
- Use Kafka only when its buffering and decoupling benefits justify the operational cost.
- Avoid single points of failure in Logstash and Kibana.
- Distribute Elasticsearch replicas across independent failure domains.
- Keep Elasticsearch data on reliable persistent storage.
- Document network flows and required ports.

## Elasticsearch

- Use explicit mappings and templates for important fields.
- Control shard count and target shard size.
- Use ILM or data-stream lifecycle management for retention.
- Keep disk utilization below critical watermarks with recovery headroom.
- Monitor JVM, filesystem cache, disk latency, and thread-pool rejections.
- Use snapshots and regularly test restores.
- Avoid manual changes to internal cluster metadata or data directories.

## Logstash and Filebeat

- Validate configuration before rollout.
- Keep pipeline changes in version control.
- Monitor parsing failures and output retries.
- Persist Filebeat registry and Logstash persistent queue where configured.
- Avoid dropping events silently.
- Use TLS and least-privilege credentials.

## Kafka

- Use appropriate replication and producer acknowledgement settings.
- Monitor ISR and consumer lag.
- Size retention for realistic outage and recovery windows.
- Protect broker disks and controller quorum.
- Never delete partition directories manually.

## Security

- Enforce TLS for HTTP and transport traffic.
- Restrict network access to Elasticsearch and Kafka.
- Use separate service identities and least privilege.
- Protect certificates and secrets.
- Audit administrative operations.
- Keep software and plugins on supported versions.

## Operations

- Define RPO, RTO, retention, and service-level objectives.
- Maintain runbooks for common failures.
- Use synthetic end-to-end log events.
- Test node loss, broker loss, Logstash outage, and restore procedures.
- Review capacity trends before disks or queues approach limits.

---

# 22. Operational Runbooks and Quick Reference

## Elasticsearch API Quick Reference

| Task | API |
|---|---|
| Cluster health | `GET /_cluster/health` |
| List nodes | `GET /_cat/nodes?v` |
| List indices | `GET /_cat/indices?v` |
| List shards | `GET /_cat/shards?v` |
| Node statistics | `GET /_nodes/stats` |
| Cluster settings | `GET /_cluster/settings` |
| Pending tasks | `GET /_cluster/pending_tasks` |
| Allocation explanation | `POST /_cluster/allocation/explain` |
| ILM status | `GET /_ilm/status` |
| ILM explanation | `GET /<index>/_ilm/explain` |
| Snapshot list | `GET /_snapshot/<repo>/_all` |
| Ingest pipelines | `GET /_ingest/pipeline` |
| Templates | `GET /_index_template` |

## Linux Service Commands

```bash
# Elasticsearch
systemctl status elasticsearch
systemctl restart elasticsearch
journalctl -u elasticsearch -f

# Logstash
systemctl status logstash
systemctl restart logstash
journalctl -u logstash -f

# Kibana
systemctl status kibana
systemctl restart kibana
journalctl -u kibana -f

# Filebeat
systemctl status filebeat
systemctl restart filebeat
journalctl -u filebeat -f
```

## Common Ports

| Component | Typical port | Purpose |
|---|---:|---|
| Elasticsearch HTTP | 9200 | REST API |
| Elasticsearch transport | 9300 | Node-to-node communication |
| Logstash Beats input | 5044 | Filebeat to Logstash |
| Logstash monitoring API | 9600 | Node/pipeline statistics |
| Kibana | 5601 | Web UI |
| Kafka | 9092 | Broker listener (deployment-specific) |
| Kafka controller | 9093 | Common KRaft controller listener (deployment-specific) |

Ports are examples; actual listener ports depend on deployment configuration.

## Essential Health Checks

```bash
# Elasticsearch
curl -k -u USER:PASSWORD https://localhost:9200/_cluster/health?pretty

# Logstash API
curl -s http://127.0.0.1:9600/

# Filebeat
filebeat test config -e
filebeat test output -e

# Kafka topic
kafka-topics.sh --bootstrap-server kafka-01:9092 --describe --topic app-logs

# Kafka consumer lag
kafka-consumer-groups.sh --bootstrap-server kafka-01:9092 --describe --group logstash-consumer
```

## Incident Triage Order

1. Is the source generating the expected log?
2. Is Filebeat harvesting and publishing?
3. Is Kafka accepting records?
4. Is consumer lag increasing?
5. Is Logstash processing events?
6. Is Elasticsearch accepting writes?
7. Is the expected index/data stream receiving documents?
8. Is Kibana querying the correct data view and time range?

---

# 23. Senior Interview Discussion Topics

A senior candidate should be able to explain and defend design decisions, not only recite commands.

1. When is Kafka justified in a logging architecture, and when is it unnecessary?
2. How do you calculate end-to-end ingestion capacity and catch-up capacity?
3. How do you design for a complete Elasticsearch data-node failure?
4. What is the difference between a replica and a backup?
5. How do you prove that a snapshot can meet the organization's RPO and RTO?
6. How do you select shard count and rollover thresholds?
7. How do you prevent mapping explosion across independently developed services?
8. How do you detect silent event loss?
9. How do you manage schema evolution without downtime?
10. How do you secure service-to-service traffic across separate network zones?
11. How do you perform a rolling upgrade without losing ingestion?
12. How do you design log retention for legal and operational requirements?
13. How do you isolate noisy tenants or services?
14. How do you troubleshoot a growing Kafka lag when Kafka itself is healthy?
15. How do you distinguish Elasticsearch CPU saturation from disk I/O saturation?
16. How do you reduce storage cost without violating search and retention requirements?
17. How do you design a multi-cluster or cross-region logging platform?
18. How do you test the full failure chain rather than testing components independently?

## Example senior-level answer structure

For architecture questions, structure the answer as:

1. Requirements and constraints.
2. Data flow and component responsibilities.
3. Availability and failure-domain design.
4. Capacity assumptions and calculations.
5. Security boundaries.
6. Retention and recovery.
7. Monitoring and alerting.
8. Failure scenarios and trade-offs.
9. Validation and operational ownership.

---

# 24. Final Interview Checklist

## Fundamentals

- [ ] Explain Elasticsearch, Logstash, Kibana, Beats, and Elastic Agent.
- [ ] Explain indices, documents, shards, replicas, and mappings.
- [ ] Explain the inverted index and Lucene segments.
- [ ] Explain refresh, flush, and translog.

## Linux and Installation

- [ ] Install and operate services using systemd.
- [ ] Configure memory map limits and file descriptors.
- [ ] Investigate JVM, disk, CPU, memory, and I/O problems.
- [ ] Validate ports, DNS, routing, and TLS.

## Architecture and Operations

- [ ] Design a multi-node Elasticsearch cluster.
- [ ] Explain master quorum and shard allocation.
- [ ] Configure and troubleshoot ILM.
- [ ] Configure Logstash pipelines and Filebeat outputs.
- [ ] Explain Kafka topics, partitions, replication, ISR, and consumer lag.
- [ ] Operate Kibana and troubleshoot connectivity.

## Security and Reliability

- [ ] Explain HTTP TLS versus transport TLS.
- [ ] Implement least-privilege service identities.
- [ ] Protect secrets and certificates.
- [ ] Configure snapshots and perform a restore test.
- [ ] Explain RPO, RTO, and disaster recovery.

## Troubleshooting

- [ ] Diagnose red/yellow cluster health.
- [ ] Diagnose disk watermark and unassigned shard problems.
- [ ] Diagnose Logstash output failures.
- [ ] Diagnose Filebeat delivery problems.
- [ ] Diagnose Kafka consumer lag and under-replicated partitions.
- [ ] Diagnose mapping conflicts and timestamp errors.
- [ ] Trace one event end-to-end.

## Senior / Expert

- [ ] Calculate ingestion rate and retention capacity.
- [ ] Design for burst traffic and downstream outages.
- [ ] Explain delivery semantics and duplicate handling.
- [ ] Plan rolling upgrades and cluster expansion.
- [ ] Lead an incident using evidence, safe remediation, and verification.

---

# Interview Answering Framework

When asked to troubleshoot a production incident, avoid jumping directly to a command or configuration change. Use this sequence:

**1. Clarify the impact:** Which services, indices, environments, and users are affected?

**2. Establish the timeline:** When did it begin? What changed immediately before it?

**3. Trace the data path:** Source → Filebeat → Kafka → Logstash → Elasticsearch → Kibana.

**4. Find the first failing boundary:** Compare event rates, errors, queues, and timestamps at each stage.

**5. State the evidence:** Mention the exact command, API, metric, or log line that supports the diagnosis.

**6. Remediate safely:** Prefer the smallest reversible change. Protect data and avoid destructive shortcuts.

**7. Verify:** Send a known test event and confirm it is searchable at the expected timestamp.

**8. Prevent recurrence:** Add monitoring, capacity, validation, automation, or documentation.

A strong senior answer explains not only *what* command to run, but also *why* it is relevant, what result is expected, what alternative causes remain, and how the fix will be verified.
