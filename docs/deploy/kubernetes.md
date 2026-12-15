# Kubernetes and load testing

Run a mock model upstream and one or more ToolCondense proxy replicas. The [Kubernetes example](https://github.com/Akgithub2028/toolcondense/tree/main/k8s) includes a Redis store, manifests, a load generator, and a Grafana dashboard. The mock keeps the measurement focused on the proxy and avoids hosted model calls.

## Run the mock workload locally

From the repository root, start the mock service and proxy in separate terminals.

```bash
PORT=9000 python k8s/mock_upstream.py
```

```bash
PYTHONPATH=. TOOLCONDENSE_HOST=127.0.0.1 \
  TOOLCONDENSE_UPSTREAM=http://127.0.0.1:9000 python k8s/serve.py
```

Then run a small workload.

```bash
python k8s/loadtest/loadgen.py --url http://127.0.0.1:8800 \
  --requests 300 --concurrency 25
```

## Deploy to a cluster

The sample workloads expect the `toolcondense-proxy:0.2.1` image. The supplied Dockerfile installs a pinned package from PyPI. Use an available distribution or adapt the image to install the package from your checkout before deploying the manifests.

1. Make the proxy image available to the cluster under the image name in both workload manifests.
2. Apply the namespace, Redis, mock upstream, and proxy deployment in that order.
3. Port-forward the proxy Service using `kubectl -n toolcondense port-forward svc/toolcondense-proxy 8800:8800`.
4. Run the load generator against `http://127.0.0.1:8800` and scrape `/metrics` for token and request counters.

See the [repository deployment walkthrough](https://github.com/Akgithub2028/toolcondense/blob/main/k8s/README.md) for exact manifest commands, the k6 runner, and Grafana setup.
