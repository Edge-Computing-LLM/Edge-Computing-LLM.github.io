---
title: Edge Computing LLM
description: Local-first GGUF inference on Ubuntu, k3s, and NVIDIA GPUs, with end-to-end observability and Codex-guided verification.
hide:
  - toc
---

<div class="edge-hero" markdown>
<span class="edge-kicker">Local-first · GPU-aware · observable · verifiable</span>

# Run and verify small language models at the edge

Deploy Ollama GGUF models on Ubuntu and k3s, expose an NVIDIA GPU safely,
observe the system end to end, and use Codex-guided verification to produce
privacy-aware operational evidence.

[Start with a fresh clone](getting-started/quickstart.md){ .md-button .md-button--primary }
[Understand the architecture](concepts/architecture.md){ .md-button }
</div>

## One platform, clear ownership

<div class="edge-grid" markdown>
<div class="edge-card" markdown>
### :material-server-network: Substrate

`k3s-nvidia-edge` owns k3s integration, the NVIDIA container runtime, GPU
Operator configuration, device discovery, and infrastructure readiness checks.
</div>

<div class="edge-card" markdown>
### :material-chart-timeline-variant: Workloads

`llm-observability-stack` owns Ollama, Open WebUI, Prometheus, Grafana,
OpenTelemetry, Redis, and resource-aware model profiles.
</div>

<div class="edge-card" markdown>
### :material-console: Control plane

`edge-cli` provides dependency-aware diagnostics, dry runs, installation,
validation, status, logs, and explicit uninstall workflows.
</div>

<div class="edge-card" markdown>
### :material-shield-check: Verification

`edge-llm-tests` and `gguf-observability` provide read-only platform validation,
runtime checks, and sanitized, schema-driven evidence.
</div>

<div class="edge-card" markdown>
### :material-robot: Codex operations

`edge-computing-openai` combines a Codex operational skill with deterministic
Go verification to inspect the platform, explain failures, produce sanitized
evidence, and propose approval-gated remediation.
</div>

<div class="edge-card" markdown>
### :material-book-open-page-variant: Documentation

`Edge-Computing-LLM-Documentation` provides the cross-repository architecture,
installation, operations, observability, security, troubleshooting, and
contributor guidance for the complete platform.
</div>
</div>

## OpenAI Build Week project

The [`edge-computing-openai`](https://github.com/Edge-Computing-LLM/edge-computing-openai)
repository presents **EdgeProof**, the OpenAI-facing verification layer for the
Edge-Computing-LLM platform.

EdgeProof uses Codex as the reasoning and operational guidance layer above
deterministic Go checks. The workflow:

1. inspects Linux, k3s, NVIDIA GPU, inference, and observability state;
2. evaluates selected operational contracts through read-only checks;
3. explains which checks passed, failed, were skipped, or were not applicable;
4. produces privacy-aware human-readable and JSON evidence; and
5. proposes remediation without changing the host or cluster until the operator
   explicitly approves the action.

This separation keeps infrastructure facts deterministic while allowing Codex
to explain results, guide troubleshooting, and help operators make safer
decisions.

[Explore EdgeProof](operations/codex-edgeproof.md){ .md-button .md-button--primary }
[View the competition repository](https://github.com/Edge-Computing-LLM/edge-computing-openai){ .md-button }

## Choose your path

=== "I am new to k3s"

    Read the [orientation](getting-started/index.md), complete the
    [prerequisites](getting-started/prerequisites.md), then follow the
    [fresh-clone quickstart](getting-started/quickstart.md).

=== "I operate the stack"

    Bookmark the [operations runbook](operations/runbook.md),
    [service access guide](operations/access-services.md), the
    [Codex and EdgeProof guide](operations/codex-edgeproof.md), and the
    [troubleshooting tree](operations/troubleshooting.md).

=== "I develop the platform"

    Start with [repository ownership](concepts/ownership-boundaries.md), the
    [Go and CLI boundaries](development/cli-go.md), and the
    [test and evidence contract](development/tests-evidence.md).

!!! warning "Local development profile"
    The validated profile uses local-only access and conservative resources.
    It is not an internet-facing production baseline. Review
    [security hardening](security/hardening.md) before exposing any service.

## Validated reference path

The documentation was reconciled on **2026-07-19** against clean local clones
of the platform repositories and a live single-node Ubuntu, k3s, and NVIDIA
deployment.

The observed system included:

- a schedulable NVIDIA GPU;
- a healthy k3s control plane;
- the NVIDIA runtime and device-plugin layer;
- Ollama and Open WebUI;
- OpenTelemetry collection;
- Prometheus, Grafana, and Alertmanager; and
- a small Gemma GGUF model using partial GPU offload.

This result is a point-in-time validation snapshot, not a guarantee for other
hardware, operating systems, Kubernetes distributions, model sizes, or future
dependency versions.

See the [validated environment](reference/validated-environment.md) for the
tested configuration, limitations, and evidence boundaries.

## Platform repositories

| Repository | Responsibility |
|---|---|
| [`edge-cli`](https://github.com/Edge-Computing-LLM/edge-cli) | Unified Go control plane for diagnostics, installation, validation, status, logs, and safe removal |
| [`k3s-nvidia-edge`](https://github.com/Edge-Computing-LLM/k3s-nvidia-edge) | k3s and NVIDIA GPU infrastructure substrate |
| [`llm-observability-stack`](https://github.com/Edge-Computing-LLM/llm-observability-stack) | Local inference, user interface, telemetry, metrics, dashboards, and supporting services |
| [`gguf-observability`](https://github.com/Edge-Computing-LLM/gguf-observability) | Read-only GGUF runtime validation and evidence |
| [`edge-llm-tests`](https://github.com/Edge-Computing-LLM/edge-llm-tests) | Cross-repository and live-cluster verification |
| [`edge-computing-openai`](https://github.com/Edge-Computing-LLM/edge-computing-openai) | Codex skill, EdgeProof verifier, sanitized evidence, and competition integration |
| [`Edge-Computing-LLM-Documentation`](https://github.com/Edge-Computing-LLM/Edge-Computing-LLM-Documentation) | Central documentation website |
| [`.github`](https://github.com/Edge-Computing-LLM/.github) | Organization profile, governance, templates, and community standards |
