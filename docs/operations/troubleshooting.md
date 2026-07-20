# Troubleshooting

Start at the bottom of the stack and stop at the first failed contract.

## Decision tree

~~~mermaid
flowchart TD
  A[Host nvidia-smi works?] -->|No| H[Repair host driver]
  A -->|Yes| B[k3s node Ready and network current?]
  B -->|No| K[Repair k3s/node address]
  B -->|Yes| C[NVIDIA RuntimeClass and allocatable GPU?]
  C -->|No| G[Diagnose Layer 1]
  C -->|Yes| D[Ollama pod Ready and PVC Bound?]
  D -->|No| L[Diagnose Layer 2 scheduling/storage]
  D -->|Yes| E[Model listed and loaded?]
  E -->|No| M[Diagnose model registration/path]
  E -->|Yes| F[Telemetry healthy?]
  F -->|No| T[Inspect targets/exporters]
  F -->|Yes| V[Run validation]
~~~

## Stale node address

Symptoms include a Ready-looking node with broken pod networking, metrics-server
failures, or kubelet scrape errors after an address change. Compare the intended
host address, k3s service arguments, and node object privately. Update k3s
configuration during a maintenance window, restart k3s, and verify CoreDNS,
metrics-server, pod networking, and node metrics.

## GPU not allocatable

~~~bash
nvidia-smi
kubectl get runtimeclass
kubectl get clusterpolicy
kubectl get pods -n gpu-operator
kubectl describe node
kubectl get events -n gpu-operator --sort-by='.lastTimestamp'
~~~

Do not debug Ollama until this layer passes.

## Monitoring components missing after a successful Helm install

On a fresh clone, build nested dependencies in order:

~~~bash
helm dependency build charts/kube-prometheus-stack
helm dependency build .
helm upgrade --install <release> . -n <namespace> <values-arguments>
~~~

Then check that the effective values enable the expected subcomponents.

## Ollama has no model

Check the PVC, mounted model path, init/registration job, Modelfile `FROM` line,
and `ollama list`. A host path that exists outside the container is not enough.

## VRAM exceeds the target

Unload every model, establish idle baseline, reduce `num_gpu`, `num_ctx`, and
`num_batch`, then load exactly one model and measure again. Remember that
`num_gpu` is a layer count and display/driver use contributes to total VRAM.

## Collect safe diagnostics

Prefer status, readiness, counts, and filtered events. Review output locally
before sharing. Do not attach Secret YAML, kubeconfig, raw logs, private
addresses, API payloads, prompts, or responses.
