# Metrics and dashboards

Prometheus is the measurement source; Grafana is the presentation layer. Validate
queries before interpreting panels.

## Initial checks

In Prometheus:

~~~promql
up
count by (job) (up)
sum by (namespace) (kube_pod_container_status_restarts_total)
~~~

For a small node, watch capacity and requests:

~~~promql
1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m]))
1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)
sum(kube_pod_container_resource_requests{resource="memory"})
~~~

Query names can vary with dependency versions. Use metric discovery in the
deployed Prometheus before adding a permanent panel.

## Dashboard design

A useful edge dashboard answers:

1. Is the node healthy?
2. Is the GPU available and below operational guardrails?
3. Is Ollama Ready and serving the intended model?
4. Are request rate and latency changing?
5. Are restarts, throttling, or storage pressure rising?
6. Are telemetry targets themselves healthy?

Version dashboards in the stack repository. Include units, time windows,
threshold rationale, and a link to the relevant runbook.

## Alert principles

Alert on sustained symptoms with an action: node unavailable, GPU missing,
repeated restarts, persistent target down, PVC pressure, or prolonged model API
failure. Avoid alerting on a single brief inference spike.
