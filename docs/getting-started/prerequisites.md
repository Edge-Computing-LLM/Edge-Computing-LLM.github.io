# Prerequisites

The supported reference path is a local Ubuntu-family host with systemd, k3s,
Helm, a working NVIDIA driver, and enough storage for container images and GGUF
models.

## Host checklist

- [ ] 64-bit Ubuntu or Xubuntu with `sudo` access
- [ ] NVIDIA GPU visible to the host through `nvidia-smi`
- [ ] k3s server active and `kubectl` configured for the intended cluster
- [ ] Helm 3 or 4 available
- [ ] Git and Go available for cloning and repository validation
- [ ] Python 3.11 only if building this documentation locally
- [ ] Free disk space for charts, images, PVCs, and explicitly supplied model files
- [ ] A local GGUF model path or permission to pull an Ollama library model

## Verify without changing the host

~~~bash
nvidia-smi
sudo systemctl is-active k3s
kubectl config current-context
kubectl get nodes -o wide
helm version --short
go version
git --version
~~~

Confirm that the context and node are the ones you intend to use. Do not proceed
just because a command returns a cluster: a stale kubeconfig can point somewhere
else.

## Capacity planning

A 1 GiB-class GPU can accelerate a compact quantized model, but it generally
cannot hold every layer. Treat `num_gpu` as a layer-count tuning input and
observed VRAM as the guardrail. It is not a hard byte limit. Start low, measure,
and increase one step at a time.

Memory requests and limits across monitoring components can exceed a small
node's capacity if every optional component is enabled. Begin with the verified
edge profile, then add components after measuring steady-state usage.

## Inputs you must supply

The repositories do not include model weights, credentials, TLS private keys,
or kubeconfig data. Keep GGUF files outside Git. Use an absolute host path only
in a private values file; public examples use `<path-to-model.gguf>`.

!!! danger "Do not expose development defaults"
    Local profiles may relax authentication and network isolation for loopback
    access. Never bind them to an untrusted interface without completing the
    [hardening checklist](../security/hardening.md).
