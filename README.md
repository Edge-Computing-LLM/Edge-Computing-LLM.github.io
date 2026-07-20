# Edge Computing LLM Documentation

[![Documentation](https://img.shields.io/badge/docs-GitHub%20Pages-6f42c1)](https://edge-computing-llm.github.io/Edge-Computing-LLM-Documentation/)
[![Built with Zensical](https://img.shields.io/badge/built%20with-Zensical-7c3aed)](https://zensical.org/)

This repository is the documentation hub for the
[Edge-Computing-LLM](https://github.com/Edge-Computing-LLM) platform: a layered,
local-first environment for Ollama GGUF inference on Ubuntu, k3s, and NVIDIA
GPUs, with Prometheus, Grafana, OpenTelemetry, and privacy-aware validation.

## Read the documentation

Visit the published [Edge Computing LLM documentation](https://edge-computing-llm.github.io/Edge-Computing-LLM-Documentation/),
or start with:

- [Architecture](https://edge-computing-llm.github.io/Edge-Computing-LLM-Documentation/concepts/architecture/)
- [Fresh-clone quickstart](https://edge-computing-llm.github.io/Edge-Computing-LLM-Documentation/getting-started/quickstart/)
- [Operations runbook](https://edge-computing-llm.github.io/Edge-Computing-LLM-Documentation/operations/runbook/)
- [Troubleshooting](https://edge-computing-llm.github.io/Edge-Computing-LLM-Documentation/operations/troubleshooting/)

## Build locally

The site is built with Zensical and Python 3.11.

```bash
python3.11 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/zensical serve
```

For the production-equivalent build:

```bash
.venv/bin/zensical build --clean --strict
```

The generated `site/` directory is intentionally not committed. GitHub Actions
builds and deploys it to GitHub Pages.

## Contribute

See [CONTRIBUTING.md](CONTRIBUTING.md). Documentation must use placeholders for
host-specific values and must never contain credentials, kubeconfig material,
private addresses, prompts, model responses, model weights, or raw logs.

## License

Documentation and original examples are available under the [MIT License](LICENSE).
