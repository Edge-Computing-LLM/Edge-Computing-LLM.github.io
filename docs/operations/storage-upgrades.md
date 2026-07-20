# Storage and upgrades

The reference stack uses k3s local-path storage for Ollama and Open WebUI. It is
simple and node-local, but its recovery properties are limited.

## Inspect storage

~~~bash
kubectl get storageclass
kubectl get pvc,pv -n llm-observability
kubectl describe pvc <claim> -n llm-observability
~~~

Check access mode, capacity, binding, reclaim policy, and the node that owns the
underlying local data.

## Backup boundaries

- Back up model manifests and Modelfiles separately from large GGUF weights.
- Export Open WebUI data according to its version-specific procedure.
- Preserve Grafana dashboards as code; do not rely only on its database.
- Save effective Helm values without Secret values.
- Test restoration on a separate path before trusting a backup.

## Upgrade sequence

1. Read release notes for k3s, GPU Operator, chart dependencies, Ollama, and UIs.
2. Back up state and record component versions.
3. Run repository tests and render the proposed charts.
4. Upgrade Layer 1 only when required, then validate it.
5. Upgrade Layer 2 and validate APIs, storage, metrics, and one model.
6. Retain the previous chart revision and model profile until acceptance passes.

## PVC deletion warning

Uninstalling a Helm release and deleting its namespace are separate operations.
Deleting a PVC backed by a `Delete` reclaim policy can remove its persistent
volume. Never include PVC deletion in routine retries.

## Disaster recovery

On a lost single node, rebuild the host and Layer 1, restore model/state data,
install Layer 2 from pinned Git revisions and values, then run the full read-only
test matrix. A recreated pod is not evidence that application data survived.
