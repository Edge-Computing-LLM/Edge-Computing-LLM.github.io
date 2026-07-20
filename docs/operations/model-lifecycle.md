# Model lifecycle

Model operations affect storage, RAM, GPU memory, and privacy. Keep model weights
outside Git and make the served name distinct from the source filename.

## Inventory

~~~bash
kubectl -n llm-observability exec <ollama-pod> -- ollama list
kubectl -n llm-observability exec <ollama-pod> -- ollama ps
~~~

`ollama list` proves registration. `ollama ps` proves current residency and the
CPU/GPU processor split.

## Create from a Modelfile

~~~bash
kubectl -n llm-observability exec <ollama-pod> -- \
  ollama create <served-model-name> -f /models/<Modelfile>
~~~

Verify the Modelfile path, base GGUF path, context, batch, and GPU layer settings
inside the pod before creation.

## Load and unload

Call a controlled inference to load the model. To release residency:

~~~bash
kubectl -n llm-observability exec <ollama-pod> -- \
  ollama stop <served-model-name>
~~~

Wait and verify `ollama ps` plus `nvidia-smi`. GPU display use and driver overhead
may remain even when the model is unloaded.

## Remove

!!! danger
    Removing an Ollama model is destructive. Confirm the served name and backup
    requirements. This does not necessarily delete an externally mounted source GGUF.

~~~bash
kubectl -n llm-observability exec <ollama-pod> -- \
  ollama rm <served-model-name>
~~~

## Upgrade

Treat a new quantization or base tag as a new model profile. Validate it
alongside—not over—the last known-good profile, then deliberately retire the old
served name after evidence and rollback needs are satisfied.
