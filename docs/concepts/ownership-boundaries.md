# Ownership boundaries

Route a failure to the lowest layer that cannot satisfy its contract.

| Symptom | First owner | Reason |
|---|---|---|
| `nvidia-smi` fails on the host | Host administrator | The Kubernetes stack cannot repair a missing host driver |
| NVIDIA RuntimeClass is missing | `k3s-nvidia-edge` | Container runtime integration belongs to Layer 1 |
| Node has no allocatable GPU | `k3s-nvidia-edge` | Device discovery/operator readiness belongs to Layer 1 |
| Ollama pod is pending after GPU readiness | `llm-observability-stack` | Workload scheduling and values belong to Layer 2 |
| Model is absent from `/api/tags` | `llm-observability-stack` | Model registration belongs to Layer 2 |
| Model serves but violates processor/profile contract | `gguf-observability` for diagnosis | It validates the served-model contract without mutating runtime |
| Cross-layer dependency order is wrong | `edge-cli` | It owns orchestration and dependency gates |
| Repository or cluster contract check is missing | `edge-llm-tests` | It owns reusable read-only test coverage |

## Rules that prevent drift

1. Do not copy Helm templates into the CLI.
2. Do not put application services in the substrate chart.
3. Do not make validation tools install or repair resources.
4. Do not commit model weights or secret material to any repository.
5. Keep generated evidence schema-stable and sanitized.
6. Prefer versioned profiles over hand-edited live objects.

## Change routing

A new model normally touches the Layer 2 model profile and Modelfile, the GGUF
observer catalog, the test matrix, and this documentation. It should not require
a Layer 1 change unless the accelerator/runtime contract itself changes.
