# Operations runbook

Use this sequence at the beginning and end of every maintenance window.

## Before a change

~~~bash
kubectl config current-context
kubectl get nodes
helm list -A
kubectl get pods -A
kubectl get pvc -A
kubectl get events -A --field-selector type=Warning
~~~

Then run the control-plane diagnostics:

~~~bash
cd "$EDGE_WORKSPACE/edge-cli"
./bin/edge doctor
./bin/edge status
~~~

Confirm the source worktrees are clean and pull only after reviewing upstream
changes. Pin release inputs when reproducibility matters.

## Change flow

1. Update chart dependencies.
2. Run unit tests, vet, chart lint, and template rendering.
3. Use the CLI dry run or `helm diff` if available.
4. Apply one ownership layer at a time.
5. Wait for readiness before continuing.
6. Run platform validation, then model validation.
7. Capture a sanitized summary and versions.

## Health checks

~~~bash
kubectl get nodes
kubectl get pods -n gpu-operator
kubectl get pods -n llm-observability
kubectl get pvc -n llm-observability
kubectl top nodes
kubectl top pods -A --containers
~~~

Metrics-server data is point-in-time. Use Prometheus for trends and alerting.

## Rollback

~~~bash
helm history <release> -n <namespace>
helm rollback <release> <revision> -n <namespace>
kubectl rollout status deployment/<name> -n <namespace>
~~~

Rollback one release at a time and verify the dependency beneath it remains
compatible. A chart rollback does not roll back host drivers, k3s, model files,
or PVC contents.

## End of window

- all intended pods are Ready;
- no new Warning events remain unexplained;
- Layer 1 reports an allocatable GPU in NVIDIA mode;
- Ollama lists the intended model and processor split;
- Prometheus targets and alerts are reviewed;
- no temporary port-forward or sensitive capture remains;
- changes, versions, and rollback decision are documented.
