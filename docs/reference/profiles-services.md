# Profiles and services

## Values profiles

| File | Intent |
|---|---|
| `values.yaml` | chart defaults; not necessarily a complete local deployment |
| `values.geforce-940m-k3s.yaml` | conservative NVIDIA edge hardware profile |
| `values.gemma-3-1b-geforce-940m-k3s.yaml` | Gemma model overlay |
| `values.llama3.2-1b-geforce-940m-k3s.yaml` | Llama 3.2 model overlay |
| `values.cpu-k3s.yaml` | CPU-only fallback |
| `values.local-k3s.example.yaml` | example site-local composition |
| `values.validation-k3s.yaml` | validation-oriented profile |
| `values.enterprise-pilot-k3s.yaml` | broader pilot composition requiring hardening |
| `values.full-stack-nvidia.example.yaml` | full NVIDIA example, not low-resource default |

Qwen profile artifacts and the current complete list live in the
[stack repository](https://github.com/Edge-Computing-LLM/llm-observability-stack).

## Service roles

| Component | Purpose | Default access |
|---|---|---|
| Ollama | model registry and inference API | internal ClusterIP; port-forward 11434 |
| Open WebUI | browser chat interface | internal ClusterIP; local port-forward |
| Prometheus | metric storage/query and rules | internal ClusterIP; port-forward 9090 |
| Grafana | dashboards | internal ClusterIP; port-forward 3000 |
| OpenTelemetry Collector | telemetry receive/process/export | internal endpoints |
| Redis | optional application state/cache | internal only |
| kube-state-metrics | Kubernetes object state metrics | Prometheus scrape |
| node-exporter | host metrics | Prometheus scrape |
| DCGM exporter | NVIDIA GPU metrics | Prometheus scrape |

Discover actual names and ports with `kubectl get services` because chart
dependency naming can change between versions.

## Storage

The validated local profile used persistent claims for Ollama and Open WebUI on
k3s local-path storage. Capacity and reclaim behavior are deployment inputs;
inspect the live objects before backup or deletion.
