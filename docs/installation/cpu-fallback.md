# CPU fallback

CPU mode keeps the same application topology while avoiding NVIDIA scheduling.
Use it to validate charts, APIs, UI connectivity, and telemetry when a GPU is
unavailable.

## Render before applying

~~~bash
cd "$EDGE_WORKSPACE/llm-observability-stack"
helm dependency build charts/kube-prometheus-stack
helm dependency build .
helm template llm-observability-stack . \
  --namespace llm-observability \
  -f values.cpu-k3s.yaml > /tmp/edge-cpu-rendered.yaml
~~~

Confirm the render contains no NVIDIA RuntimeClass, GPU resource request, or
GPU-only node selector.

## Install

~~~bash
helm upgrade --install llm-observability-stack . \
  --namespace llm-observability --create-namespace \
  -f values.cpu-k3s.yaml
~~~

## Validate the distinction

~~~bash
kubectl get pods -n llm-observability
kubectl -n llm-observability exec <ollama-pod> -- ollama ps
~~~

Record the run as `cpu`. Do not compare its latency directly with a GPU run
unless model, quantization, context, batch, prompt, thermal state, and sampling
settings are controlled.

## Moving back to NVIDIA

Re-run Layer 1 validation, render the GPU values, then use
`helm upgrade --install` with the hardware and model overlays. Watch for a
rollout that remains pinned to CPU because old effective values were retained.
Use `helm get values` to verify.
