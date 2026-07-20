# Orientation

Edge Computing LLM is a collection of repositories that turns a Linux host into
a small, observable LLM platform. It is intentionally split into layers so a
GPU runtime failure is not confused with a model-serving failure.

## What you will run

~~~mermaid
flowchart LR
  U[Browser or API client] --> W[Open WebUI]
  U --> O[Ollama API]
  W --> O
  O --> M[GGUF model]
  O --> G[NVIDIA GPU + system RAM]
  P[Prometheus] --> D[Grafana]
  X[DCGM exporter] --> P
  K[kube-state + node metrics] --> P
  T[OpenTelemetry Collector] --> P
~~~

The default local profile uses `ClusterIP` services and local `kubectl
port-forward` sessions. Model files stay on persistent storage. GPU layers are
selected conservatively; system RAM carries the remainder.

## Learning path

1. Verify the [host prerequisites](prerequisites.md).
2. Follow the [fresh-clone quickstart](quickstart.md).
3. Send a safe [first inference](first-inference.md).
4. Learn the [architecture and ownership model](../concepts/architecture.md).
5. Adopt the [operations runbook](../operations/runbook.md).

## Words used throughout

- **Layer 1 / substrate:** k3s and NVIDIA enablement.
- **Layer 2 / workload:** Ollama and the telemetry applications.
- **profile:** a Helm values overlay for a hardware or model scenario.
- **read-only validation:** checks that observe state without mutating it.
- **evidence:** redacted summaries that deliberately exclude sensitive runtime data.

!!! tip
    Use `edge doctor` before an installation and `edge status` afterward. These
    commands turn a long series of manual checks into a consistent diagnostic path.
