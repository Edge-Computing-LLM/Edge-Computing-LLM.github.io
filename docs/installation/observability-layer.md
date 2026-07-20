# LLM and observability layer

Layer 2 deploys inference, UI, metrics, traces, exporters, and dashboards after
the accelerator substrate is healthy.

## Build dependencies and validate

~~~bash
cd "$EDGE_WORKSPACE/llm-observability-stack"
helm dependency build charts/kube-prometheus-stack
helm dependency build .
helm lint .
helm template llm-observability-stack . \
  --namespace llm-observability \
  -f values.geforce-940m-k3s.yaml > /tmp/edge-rendered.yaml
~~~

Inspect the render for unexpected node selectors, host paths, service types, and
secrets. Remove the temporary file after review if it contains private values.

## Install a profile

~~~bash
helm upgrade --install llm-observability-stack . \
  --namespace llm-observability \
  --create-namespace \
  -f values.geforce-940m-k3s.yaml
~~~

Model-specific overlays are applied after the hardware profile:

~~~bash
helm upgrade --install llm-observability-stack . \
  --namespace llm-observability \
  --create-namespace \
  -f values.geforce-940m-k3s.yaml \
  -f values.gemma-3-1b-geforce-940m-k3s.yaml
~~~

Later files override earlier files. Keep secrets in a separate untracked values
file or Kubernetes Secret, never in a committed overlay.

## Rollout gates

~~~bash
helm status llm-observability-stack -n llm-observability
kubectl get pods -n llm-observability
kubectl get services -n llm-observability
kubectl get pvc -n llm-observability
kubectl get prometheus,servicemonitor,prometheusrule -n llm-observability
kubectl get events -n llm-observability --sort-by='.lastTimestamp'
~~~

Do not treat `Running` as sufficient. Multi-container pods must show all
containers Ready, PVCs must be Bound, and metrics targets must be healthy.

## Values composition

Use this order:

1. root defaults;
2. environment/hardware profile;
3. model profile;
4. untracked site-local security and storage values.

Capture `helm get values --all` privately after a successful deployment so an
operator can explain the effective state.
