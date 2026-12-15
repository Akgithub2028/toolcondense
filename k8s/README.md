# Deploy and load-test the ToolCondense proxy

[Project overview](../README.md) · [Proxy configuration](../docs/deploy/proxy.md) · [Benchmark guide](../benchmarks/README.md)

This deployment runs the ToolCondense HTTP proxy in front of a mock model endpoint. The mock lets you measure compression throughput and request latency without calling a hosted model. Replicas can share a Redis expansion store, and Prometheus metrics show how many input tokens the proxy saves.

| Component | Role |
| :-- | :-- |
| [Proxy entry point](serve.py) | Configures the upstream, token budget, optional Redis store, and metrics. |
| [Mock upstream](mock_upstream.py) | Returns canned OpenAI- or Anthropic-shaped responses. |
| [Load generator](loadtest/loadgen.py) | Reports successful requests per second, p50/p99 latency, and token savings. |
| [Kubernetes manifests](manifests/) | Deploy the namespace, Redis, mock upstream, proxy Service, and autoscaler. |
| [Grafana dashboard](grafana-dashboard.json) | Visualizes the token counters from Prometheus. |

## Try it locally

From the repository root, run each command in a separate terminal.

**Terminal 1 · Mock model endpoint**

```bash
PORT=9000 python k8s/mock_upstream.py
```

**Terminal 2 · Compression proxy**

```bash
PYTHONPATH=. TOOLCONDENSE_HOST=127.0.0.1 \
  TOOLCONDENSE_UPSTREAM=http://127.0.0.1:9000 python k8s/serve.py
```

**Terminal 3 · Load test**

```bash
python k8s/loadtest/loadgen.py --url http://127.0.0.1:8800 \
  --requests 300 --concurrency 25
```

## Run on Kubernetes

Build the image and make it available to the cluster before applying the manifests. The [Dockerfile](Dockerfile) installs a pinned distribution from PyPI, so the configured package version must be available to build it. The image name in both workload manifests is `toolcondense-proxy:0.2.1`. Make the image accessible to the cluster under the manifest name, or use the registry-qualified name in both workloads.

```bash
docker build -t toolcondense-proxy:0.2.1 k8s/
kubectl apply -f k8s/manifests/namespace.yaml
kubectl apply -f k8s/manifests/redis.yaml
kubectl apply -f k8s/manifests/mock-upstream.yaml
kubectl apply -f k8s/manifests/proxy-deploy.yaml
kubectl -n toolcondense rollout status deployment/toolcondense-proxy
kubectl -n toolcondense port-forward svc/toolcondense-proxy 8800:8800
```

With port-forwarding active, run the load generator from a second terminal.

```bash
python k8s/loadtest/loadgen.py --url http://127.0.0.1:8800 \
  --requests 5000 --concurrency 100 --price-per-mtok 3.0
```

You can also run [the k6 workload](loadtest/k6.js) with `k6 run -e URL=http://127.0.0.1:8800 -e VUS=100 k8s/loadtest/k6.js`.

> [!TIP]
> For a fixed-replica comparison, disable autoscaling for the experiment, wait for the requested replica count to become ready, and repeat the same workload at each size.

## Read the measurements

Scrape `/metrics` with Prometheus and import the dashboard into Grafana. Compare throughput and latency with the same payload, concurrency, and token budget. The optional cost estimate multiplies the saved input tokens by `--price-per-mtok`; it is a calculation from the supplied rate.

A previous single-process run against the mock upstream reported **98.9% fewer tool-output tokens** and about **6 requests per second**. The cluster manifests let you measure how throughput changes with replica count.
