# Hardening checklist

Complete this review before shared or network-facing use.

## Access and identity

- [ ] Keep services `ClusterIP` unless an approved ingress path exists.
- [ ] Enable authentication for Open WebUI and Grafana.
- [ ] Replace all development credentials with Kubernetes Secrets.
- [ ] Apply least-privilege RBAC and separate operator from viewer roles.
- [ ] Terminate TLS with managed certificates.
- [ ] Restrict administrative APIs by network and identity.

## Workloads and network

- [ ] Enable default-deny NetworkPolicies and explicit flows.
- [ ] Drop Linux capabilities and avoid privileged pods unless NVIDIA requires it.
- [ ] Use read-only root filesystems and non-root users where supported.
- [ ] Restrict hostPath mounts and model mounts.
- [ ] Define CPU/memory requests and limits based on measurements.
- [ ] Apply namespace quotas, Pod Security controls, and admission policy.

## Supply chain

- [ ] Pin container image digests and chart versions.
- [ ] Verify GGUF source, license, and checksum.
- [ ] Scan source, dependencies, images, and manifests.
- [ ] Protect `main`, require review and passing CI.
- [ ] Keep Actions pinned to reviewed major or commit references per policy.

## Data and operations

- [ ] Define prompt/chat retention and deletion behavior.
- [ ] Encrypt sensitive backup material and test restore.
- [ ] Exclude content from logs, traces, and public evidence.
- [ ] Monitor failed authentication, restarts, saturation, and target loss.
- [ ] Rehearse rollback, credential rotation, and node loss.

!!! warning
    GPU Operator requires elevated host integration. Review its upstream security
    model and generated permissions for the exact deployed version.
