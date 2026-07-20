# Access services

The local profile keeps services inside the cluster. Use loopback port-forwarding
for operator access and close it when finished.

## Discover first

~~~bash
kubectl get services -n llm-observability
kubectl get endpointslices -n llm-observability
~~~

## Common tunnels

~~~bash
# Ollama
kubectl -n llm-observability port-forward service/<ollama-service> 11434:11434

# Open WebUI
kubectl -n llm-observability port-forward service/<open-webui-service> 8080:80

# Grafana
kubectl -n llm-observability port-forward service/<grafana-service> 3000:80

# Prometheus
kubectl -n llm-observability port-forward service/<prometheus-service> 9090:9090
~~~

Open `http://127.0.0.1:<port>`. By default, `kubectl port-forward` listens on
loopback; do not add `--address 0.0.0.0` to a development profile.

## API checks

~~~bash
curl --fail http://127.0.0.1:11434/api/tags
curl --fail http://127.0.0.1:9090/-/ready
curl --fail http://127.0.0.1:3000/api/health
~~~

Avoid `curl -v` in evidence collection because verbose output can expose
authorization headers.

## Shared access

For multi-user access, do not replace port-forwarding with a bare NodePort.
Design TLS termination, authentication, authorization, network policies,
rate limits, session security, and secret management together. Review
[Hardening](../security/hardening.md).
