# CLI reference

This is a cross-repository map, not a substitute for version-matched `--help`.

## edge-cli

~~~text
edge [global flags] <command>

doctor
status
install infra|observability|all
uninstall
validate infra|observability
logs
config
repo doctor
~~~

Important global behavior:

- `--dry-run` renders intended work without applying it;
- mutating commands require `--yes`;
- repository paths can be supplied explicitly to avoid stale discovery;
- kubeconfig/context must be verified before cluster operations.

See the authoritative [command reference](https://github.com/Edge-Computing-LLM/edge-cli/blob/main/docs/COMMANDS.md).

## k3s-nvidia-edge

The component CLI provides `doctor`, `install`, `status`, `validate`,
`cleanup-legacy`, `repos`, `charts`, `print-commands`, and `uninstall`. Prefer
`edge` for cross-layer orchestration and this CLI for isolated Layer 1 diagnosis.

See [component commands](https://github.com/Edge-Computing-LLM/k3s-nvidia-edge/blob/main/docs/commands.md).

## edge-llm-tests

~~~bash
go run ./cmd/edge-llm-tests -mode repository -root ..
go run ./cmd/edge-llm-tests -mode cluster -root ..
go run ./cmd/edge-llm-tests -mode all -root ..
~~~

## gguf-observe

~~~text
gguf-observe [model contract flags] validate
gguf-observe [model contract flags] snapshot --output <file>
gguf-observe report --input <snapshot> --output <report>
gguf-observe [model contract flags] smoke [smoke flags]
~~~

Use `-1` for an expected parameter that should not be asserted. Snapshot/report
are sanitized; smoke output evidence excludes prompt and response.
