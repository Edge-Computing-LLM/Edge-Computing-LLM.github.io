# Accelerator modes

The CLI and charts distinguish GPU-backed execution, automatic detection, and
CPU fallback. Choose explicitly when repeatability matters.

## Automatic mode

Automatic detection is convenient for a known single-node host. It probes host
and cluster capabilities, then selects a supported path. It does not guarantee
that an interrupted first install left every runtime component healthy; run the
doctor and inspect its decision before applying.

## NVIDIA mode

NVIDIA mode requires all of these contracts:

- host driver responds to `nvidia-smi`;
- k3s/containerd has an NVIDIA-capable runtime;
- a relevant RuntimeClass exists;
- the node advertises `nvidia.com/gpu`;
- GPU Operator components are Ready;
- the workload profile requests the intended runtime/resource behavior.

## CPU mode

CPU fallback avoids NVIDIA scheduling and sets Ollama to CPU execution. It is
useful for functional validation or unsupported hardware, but latency and memory
behavior differ. A passing CPU smoke test does not validate GPU integration.

## VRAM guardrails

Ollama's `num_gpu` controls a number of offloaded layers, not megabytes. To stay
near a target:

1. unload other models;
2. record idle GPU usage;
3. select a small quantized model and low context/batch settings;
4. start with a conservative layer count;
5. load once and measure `nvidia-smi` plus `ollama ps`;
6. reduce layers if total observed usage exceeds the operational guardrail.

MIG is the mechanism for a true hardware partition on supported GPUs. Consumer
GPUs without MIG cannot turn `num_gpu` into a strict VRAM cap.
