# Tests and evidence

`edge-llm-tests` is the cross-repository acceptance runner. It invokes existing
Go, Git, Helm, Kubernetes, and NVIDIA tools without installing packages or
changing cluster state.

## Run all checks

~~~bash
cd "$EDGE_WORKSPACE/edge-llm-tests"
go run ./cmd/edge-llm-tests -mode all -root ..
~~~

Focused modes:

~~~bash
go run ./cmd/edge-llm-tests -mode repository -root ..
go run ./cmd/edge-llm-tests -mode cluster -root ..
go run ./cmd/edge-llm-tests -mode all -root .. -output results/manual-run
~~~

Exit codes are `0` for all required checks passing, `1` for recorded findings,
and `2` for invalid configuration or an evidence-write failure.

## Model-selectable contract

~~~bash
GGUF_MODEL='<served-model-name>' \
GGUF_VRAM_CEILING_MIB=900 \
GGUF_EXPECTED_NUM_GPU=<layers> \
GGUF_EXPECTED_NUM_CTX=256 \
GGUF_EXPECTED_NUM_BATCH=1 \
go run ./cmd/edge-llm-tests -mode cluster -root ..
~~~

The ceiling is an observed total-device guardrail. Choose the expected layer
count from the model/hardware profile, not by copying another model.

## Evidence output

A run can produce `report.md`, `summary.json`, and privacy-safe smoke metadata.
Before committing:

- verify schema/version and timestamp;
- ensure commands and failures are bounded and sanitized;
- scan for tokens, private addresses, paths, host identifiers, and environment data;
- confirm no raw logs, prompts, responses, or weights are present;
- label the result as a point-in-time observation.

Validation is read-only. A failure routes to an owner; the test runner must not
silently repair the cluster.
