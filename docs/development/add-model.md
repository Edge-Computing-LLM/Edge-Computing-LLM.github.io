# Add a GGUF model

Adding a model is primarily a Layer 2 and validation-catalog change.

## 1. Establish provenance

Record the upstream project, license, exact filename/tag, quantization, checksum,
and any redistribution restriction. Do not add the weight to Git.

## 2. Add deployment artifacts

In `llm-observability-stack`:

1. add a model-qualified Modelfile;
2. add a values overlay that selects the served alias and source;
3. use conservative context, batch, and GPU layers;
4. update chart/readme profile references;
5. render all supported profiles to ensure no regression.

## 3. Tune on the target class

Unload other models, measure idle VRAM, deploy the new profile, and increase
offloaded layers gradually. Measure total VRAM, system RAM, processor split,
load time, and a fixed smoke duration. Stop below the operational guardrail.

## 4. Extend validation

No Go source change is normally required in `gguf-observability`. Supply the new
alias and expected parameters:

~~~bash
./bin/gguf-observe \
  --model <served-model-name> \
  --vram-ceiling-mib <ceiling> \
  --expected-num-gpu <layers> \
  --expected-num-ctx <context> \
  --expected-num-batch <batch> \
  validate
~~~

Add the profile to its catalog and the cross-repository test matrix.

## 5. Document and review

Document supported hardware, source requirements, parameter rationale,
limitations, and rollback. Never include the prompt/response used for smoke
testing in committed evidence.
