# Glossary

**DCGM**

: NVIDIA Data Center GPU Manager; the exporter exposes supported GPU metrics to Prometheus.

**GGUF**

: A file format commonly used for quantized model weights and metadata.

**GPU Operator**

: NVIDIA's Kubernetes operator for managing GPU runtime components and device discovery.

**Layer 1**

: The k3s/NVIDIA substrate owned by `k3s-nvidia-edge`.

**Layer 2**

: The inference and telemetry workloads owned by `llm-observability-stack`.

**MIG**

: Multi-Instance GPU, hardware partitioning available only on supported NVIDIA GPUs.

**Modelfile**

: Ollama's declarative recipe for a base model and runtime parameters.

**Operational ceiling**

: A measured threshold used by validation; it is not necessarily enforced isolation.

**Partial offload**

: Execution where some model layers use the GPU and the remainder use system RAM/CPU.

**Profile**

: A versioned Helm values overlay for a hardware, model, or environment scenario.

**PVC**

: PersistentVolumeClaim, the Kubernetes request binding an application to storage.

**RuntimeClass**

: A Kubernetes object selecting a container runtime handler such as NVIDIA.

**Sanitized evidence**

: A bounded result that proves selected facts while excluding secrets, identity,
  addresses, raw logs, prompts, responses, and weights.

**ServiceMonitor**

: A Prometheus Operator resource describing how Prometheus discovers a service target.
