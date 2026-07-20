# NVIDIA substrate

Layer 1 installs and validates the Kubernetes-side NVIDIA integration. Complete
this layer before installing an Ollama GPU profile.

## Preferred CLI path

~~~bash
cd "$EDGE_WORKSPACE/edge-cli"
./bin/edge doctor
./bin/edge --dry-run install infra \
  --repo-path "$EDGE_WORKSPACE/k3s-nvidia-edge"
./bin/edge install infra \
  --repo-path "$EDGE_WORKSPACE/k3s-nvidia-edge" \
  --yes
~~~

Read the dry-run output before using `--yes`. The exact release and namespace
come from the version-matched repository configuration.

## Direct repository path

Use the component CLI when diagnosing Layer 1 in isolation:

~~~bash
cd "$EDGE_WORKSPACE/k3s-nvidia-edge"
go test ./...
go vet ./...
go build -o bin/k3s-nvidia-edge ./cmd/k3s-nvidia-edge
./bin/k3s-nvidia-edge doctor
./bin/k3s-nvidia-edge print-commands
~~~

Follow the checked-in [installation guide](https://github.com/Edge-Computing-LLM/k3s-nvidia-edge/blob/main/docs/installation.md)
for the current install flags.

## Readiness contract

Layer 1 is ready only when all checks pass:

~~~bash
kubectl get runtimeclass
kubectl get clusterpolicy
kubectl get pods -n gpu-operator
kubectl get node -o jsonpath='{.items[0].status.capacity.nvidia\.com/gpu}{"\n"}'
kubectl get node -o jsonpath='{.items[0].status.allocatable.nvidia\.com/gpu}{"\n"}'
~~~

Expected invariants:

- an NVIDIA RuntimeClass is present;
- GPU Operator policy is ready;
- operator, device plugin, toolkit, feature discovery, and telemetry pods are ready;
- GPU capacity and allocatable count are non-zero;
- a purpose-built CUDA validator can complete.

## Why the layer is separate

Reinstalling Ollama cannot fix a missing runtime or device resource. Keeping
Layer 1 independent makes rollback, upgrades, and ownership explicit and
prevents application charts from acquiring host-level responsibilities.
