# Test matrix

Use the smallest test that proves the changed contract, then run the full gate
before release.

| Area | Repository gate | Live gate | Owner |
|---|---|---|---|
| Organization/profile | Markdown links and policy review | public render review | `.github` |
| CLI | format, unit/race, vet, build | doctor/status/dry-run/validate | `edge-cli` |
| NVIDIA substrate | format, unit/race, vet, build, chart lint/render | runtime, operator, allocatable GPU, CUDA validator | `k3s-nvidia-edge` |
| Workload stack | Go checks, nested dependencies, lint, profile renders | pods, PVCs, APIs, targets, one inference | `llm-observability-stack` |
| Platform tests | format, unit/race, vet, build | repository + cluster mode | `edge-llm-tests` |
| GGUF observer | format, unit/race, vet, build | selected-model contract and optional smoke | `gguf-observability` |
| Documentation | strict Zensical build | GitHub Pages smoke and link review | documentation repo |

## Acceptance criteria

- every required check passes;
- no test mutated cluster state unless explicitly designated and approved;
- the intended Git revisions and profiles are recorded;
- no Warning event or missing target remains unexplained;
- model registration, residency, and processor split agree;
- VRAM remains below the chosen observational ceiling;
- evidence passes privacy review.

## Performance tests

Report warm/cold state, model digest or checksum, quantization, context, batch,
sampling settings, prompt category, request count, duration statistic,
hardware/driver versions, and thermal state. Never compare unqualified single
request durations as a benchmark.
