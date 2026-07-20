# Development setup

Each implementation repository is an independent Go module with its own tests
and contribution policy. Work in focused branches and avoid cross-repository
copying.

## Toolchain

- Go version required by each repository's `go.mod`
- Git, Helm, kubectl, and a configured test cluster for integration checks
- system tools such as `nvidia-smi` only for live GPU validation
- Python 3.11 and Zensical only for this documentation repository

## Standard Go gate

~~~bash
gofmt -w ./cmd ./internal
go test ./...
go test -race ./...
go vet ./...
go build ./...
~~~

Use the repository's Makefile or documented build target when it adds chart
rendering, schema checks, or multiple binaries.

## Helm gate

~~~bash
helm dependency build <nested-chart-if-documented>
helm dependency build .
helm lint .
helm template <release> . -n <namespace> -f <profile> >/tmp/rendered.yaml
~~~

Review and remove temporary output. Never render real secret values into a
shared artifact.

## Documentation site

~~~bash
python3.11 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/zensical serve
.venv/bin/zensical build --clean --strict
~~~

The project pins Zensical for deterministic builds. Update the pin in a separate
pull request with a successful strict build and visual review.
