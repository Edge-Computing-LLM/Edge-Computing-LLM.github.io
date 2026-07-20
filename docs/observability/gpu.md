# GPU observability

GPU telemetry comes from the NVIDIA substrate and DCGM exporter. The exact
metric set depends on hardware, driver, and DCGM support.

## Three views

| View | Tool | What it proves |
|---|---|---|
| Host | `nvidia-smi` | driver sees the device and reports point-in-time usage |
| Kubernetes | node capacity + RuntimeClass + operator pods | scheduler can expose the resource |
| Model runtime | `ollama ps` | intended model is resident and its CPU/GPU split |

Use all three. None is sufficient alone.

## Operational measurements

Record:

- idle VRAM baseline before model load;
- peak and steady usage during a controlled smoke request;
- model profile, quantization, context, batch, and offloaded layer count;
- temperature/throttling observations during sustained runs;
- system RAM and swap behavior.

## Guardrail alerting

A 900 MiB operating target on a 1 GiB device should leave margin for the display,
driver, and measurement noise. Alert before the target, not at the physical
limit. A software parameter cannot enforce hard isolation on a non-MIG GPU.

## DCGM limitations

Some older consumer GPUs expose only a subset of DCGM fields. Treat absent
metrics as unsupported until verified, not as zeros. Keep host `nvidia-smi` and
runtime checks in the acceptance matrix.
