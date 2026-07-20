# Threat model

The reference system is local-first, but it processes valuable model files and
potentially sensitive user content. The trust boundary includes the host,
k3s control plane, container images, charts, model sources, UIs, storage, and
operator workstation.

## Assets

- model weights and licenses;
- prompts, responses, embeddings, and chat history;
- cluster credentials and Kubernetes Secrets;
- local host and network identity;
- observability data and dashboards;
- persistent UI/model data;
- software supply-chain integrity.

## Principal threats

| Threat | Example | Primary mitigation |
|---|---|---|
| Accidental exposure | unauthenticated UI bound to LAN | ClusterIP, loopback tunnels, authenticated TLS ingress |
| Secret disclosure | Secret YAML or verbose HTTP in an issue | redaction, bounded evidence, secret manager |
| Supply-chain compromise | mutable image/model tag | pin digests/checksums, provenance review |
| Privilege escalation | broad host mount or privileged pod | minimize privileges and mounts, policy enforcement |
| Model-data leakage | raw prompt/response in logs | disable content capture, retention policy, access control |
| Resource exhaustion | concurrent models on 1 GiB GPU | quotas, one-model workflow, limits and alerts |
| Data loss | local-path PVC removed with node | tested backup/restore and explicit deletion policy |

## Assumptions

The single-node development host is trusted and physically controlled. That
assumption does not transfer to shared clusters. The default profile is not a
multi-tenant isolation boundary.
