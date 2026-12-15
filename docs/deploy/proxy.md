# HTTP proxy

Start the proxy with the upstream base URL for your model provider.

```bash
toolcondense proxy --upstream https://api.openai.com/v1 --max-tokens 400
```

| Client | Local base URL | Request content compressed |
| :-- | :-- | :-- |
| OpenAI Chat Completions | `http://127.0.0.1:8800/v1` | Messages with `role: "tool"` |
| Anthropic Messages | `http://127.0.0.1:8800` | `tool_result` blocks. Start the proxy with `--upstream https://api.anthropic.com/v1`. |

The proxy uses the latest user message as the relevance query. If transformation fails, it forwards the original request body. Prometheus metrics are available at `/metrics`. [See the deployment guide for load testing and replica configuration.](kubernetes.md)

## Observe compression

```bash
curl http://127.0.0.1:8800/metrics
```

The proxy exposes counters for compressed messages, tokens in and out, token savings, transformation failures, and upstream failures. It binds to loopback by default. A shared expansion store can be configured through the Python server entry point. The Kubernetes example wires Redis through its own entry point.
