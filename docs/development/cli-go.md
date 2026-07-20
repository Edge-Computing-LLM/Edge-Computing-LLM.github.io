# CLI and Go boundaries

Go is the primary automation language. The CLIs use explicit command execution,
structured results, bounded output, and testable dependency gates.

## edge-cli command families

- `doctor`: host and cluster prerequisites;
- `status`: current cross-layer state;
- `install infra|observability|all`: ordered, confirmed mutations;
- `uninstall`: explicit removal flow;
- `validate`: post-install checks;
- `logs`: bounded diagnostics;
- `config`: user configuration;
- `repo doctor`: repository discovery and compatibility.

Use `edge --help` and `edge <command> --help` as the version-matched reference.
Mutating commands require `--yes`; inspect `--dry-run` first.

## Reusable package boundary

`k3s-nvidia-edge` exposes substrate functionality as a Go package for the
control plane. Downstream code should call that boundary rather than shelling
out to a legacy CLI or copying its templates.

## Language policy

- Go owns control flow, validation, sanitization, and durable automation.
- Helm templates own Kubernetes application manifests and configuration.
- Shell commands in documentation are operator examples, not hidden lifecycle scripts.
- Python is not a runtime dependency of the platform CLIs.
- JavaScript/UI code belongs only in UI components that require it.

## Safe command design

New mutating commands need target discovery, dry-run output, explicit consent,
timeouts, bounded logs, and idempotent behavior. New read-only commands must
still redact environment values, addresses, credentials, and model content.
