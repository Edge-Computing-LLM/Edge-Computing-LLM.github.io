# Model profiles

The stack contains model overlays and Modelfiles for compact Gemma, Qwen, and
Llama 3.2 scenarios. Availability still depends on the operator supplying or
pulling the corresponding model.

| Profile family | Typical source | Purpose | Low-VRAM approach |
|---|---|---|---|
| Gemma 3 1B IT GGUF | local GGUF | Verified small-model edge path | conservative `num_gpu`, context 256, batch 1 |
| Qwen 1.8B chat GGUF | local GGUF | Legacy compact chat validation | sequential loading and measured layer offload |
| Llama 3.2 1B | Ollama library or local cache | Small general model path | low context, conservative offload |

## Local GGUF Modelfile

~~~dockerfile
FROM /models/<model-file.gguf>

PARAMETER num_ctx 256
PARAMETER num_batch 1
PARAMETER num_gpu <measured-layer-count>
~~~

The path is resolved inside the Ollama container. Mount the directory read-only
where practical and keep the weight outside the repository.

## Library model Modelfile

~~~dockerfile
FROM llama3.2:1b

PARAMETER num_ctx 256
PARAMETER num_batch 1
PARAMETER num_gpu <measured-layer-count>
~~~

Pin the exact base tag expected by the deployment. A mutable model name weakens
reproducibility.

## Sequential validation on small GPUs

Load one model at a time:

1. unload the current model and confirm GPU memory returns near baseline;
2. apply one model overlay;
3. wait for Ollama and registration readiness;
4. run runtime validation and one smoke inference;
5. capture only sanitized evidence;
6. unload before the next model.

Concurrent residency invalidates a 900 MiB-style operational guardrail and may
trigger host-level memory pressure.

!!! important
    The checked-in `num_gpu` is a validated starting point for one reference
    machine, not a portable VRAM guarantee. Re-measure on every GPU/driver/model
    combination.
