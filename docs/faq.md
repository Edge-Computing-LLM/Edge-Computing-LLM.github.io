# Frequently asked questions

## Is 900 MiB a hard GPU memory cap?

No. The project treats it as an observed total-device ceiling. Ollama's
`num_gpu` controls offloaded layers. A non-MIG GPU still exposes the entire
device, and display/driver allocations count toward observed usage.

## Why does the model use both CPU and GPU?

The low-VRAM profile deliberately offloads only some layers. Remaining layers
run using system RAM/CPU so a compact model can operate on a 1 GiB-class GPU.

## Why are Grafana or exporters missing after Helm reported success?

On a fresh clone, build the nested `charts/kube-prometheus-stack` dependencies
before the root chart dependencies. Then render and inspect the effective values.

## Can I expose Open WebUI with NodePort?

Technically yes, but the local profile is not hardened for untrusted networks.
Use authenticated TLS ingress, NetworkPolicies, Secrets, RBAC, and an explicit
security review rather than an unauthenticated NodePort.

## Does edge-llm-tests fix failures?

No. Its cluster probes are read-only. A finding identifies an ownership layer;
the operator decides and authorizes remediation.

## Are model weights included?

No. Operators supply or pull models subject to their licenses. Repositories
contain profiles and Modelfiles, not weights.

## Can several models stay loaded on a small GPU?

Not under the low-VRAM reference workflow. Validate sequentially and verify
each model unloads before loading the next.

## Why pass repository paths explicitly?

A user configuration can remember an older checkout. Explicit `--repo-path` or
repository flags make fresh-clone validation reproducible.

## Is the reference deployment production ready?

It is a validated local development/pilot architecture. Production requires
authentication, TLS, network policy, hardened workload security, secret
management, backups, supply-chain controls, HA/capacity decisions, and review.

## Where should I report a problem?

Use the repository that owns the failed contract. For cross-repository questions,
start with [the organization support policy](https://github.com/Edge-Computing-LLM/.github/blob/main/SUPPORT.md)
and include sanitized versions, commands, and pass/fail facts.
