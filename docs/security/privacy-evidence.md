# Privacy and evidence

Evidence should prove a contract without reproducing the private runtime.

## Never persist publicly

- credentials, tokens, cookies, kubeconfig, or Secret values;
- private IPs, interfaces, machine IDs, volume UUIDs, or personal host paths;
- environment variables or full process arguments;
- raw pod logs and Kubernetes object dumps;
- prompts, model responses, chat history, embeddings, or user content;
- GGUF weights, model blobs, archives, or backups.

## Safe facts

- schema and tool version;
- UTC observation time;
- repository revision and clean/dirty state;
- pass, fail, skip, and reason code;
- component version;
- readiness counts;
- model profile alias and quantization label;
- aggregate duration, processor category, and VRAM MiB;
- bounded, sanitized failure classification.

## Review procedure

1. Generate evidence with the project tool.
2. Inspect it locally as plain text and JSON.
3. Search for URL schemes, address patterns, token names, home/media paths, and
   suspicious high-entropy strings.
4. Remove raw temporary files.
5. Have another reviewer validate that redaction preserved diagnostic meaning.

Sanitization is defense in depth, not permission to collect unnecessary data.
If a field is not needed to prove the contract, do not collect it.
