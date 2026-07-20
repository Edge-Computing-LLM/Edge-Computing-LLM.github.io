# Telemetry flow

The observability layer combines infrastructure metrics, Kubernetes state, GPU
telemetry, and application instrumentation.

~~~mermaid
flowchart LR
  NE[node-exporter] --> P[Prometheus]
  KSM[kube-state-metrics] --> P
  DCGM[DCGM exporter] --> P
  APP[Instrumented services] --> OTEL[OpenTelemetry Collector]
  OTEL --> P
  API[Kubernetes API / kubelet] --> P
  P --> G[Grafana]
  P --> A[Prometheus rules]
~~~

## Signals

- **Node metrics:** CPU, memory, filesystem, and host pressure.
- **Kubernetes state:** desired versus current workload state.
- **GPU metrics:** memory, utilization, temperature, power, and process context
  where supported by the GPU/driver/DCGM combination.
- **Application metrics/traces:** request and component behavior when explicitly
  instrumented.

Logs are not automatically safe evidence. They can contain prompts, responses,
headers, private paths, and addresses.

## Validate the pipeline

~~~bash
kubectl get servicemonitor,prometheusrule -n llm-observability
kubectl get pods -n llm-observability
kubectl -n llm-observability port-forward service/<prometheus-service> 9090:9090
curl --fail http://127.0.0.1:9090/-/ready
~~~

In Prometheus, review `up` by job before trusting a dashboard. A rendered
dashboard with no data is not a healthy telemetry path.
