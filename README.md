# ToolCondense

<!-- mcp-name: io.github.Akgithub2028/toolcondense -->

**Compress large tool responses before they enter an LLM agent’s context.** ToolCondense is a Python package and command-line tool for shortening JSON, HTML, tables, logs, and plain text. It uses the agent’s query to select relevant details and can keep the full response available by reference.

**[PyPI package](https://pypi.org/project/toolcondense/)** · **Python 3.9+** · **No required runtime dependencies** · **[MIT license](LICENSE)** · **[Source on GitHub](https://github.com/Akgithub2028/toolcondense)**

[Quickstart](#quickstart) · [Project scope](#project-scope) · [Documentation site](https://akgithub2028.github.io/toolcondense/) · [Benchmarks](benchmarks/README.md) · [Deployment](k8s/README.md)

## Quickstart

Install ToolCondense from PyPI and run the built-in demo.

```bash
python -m pip install toolcondense
toolcondense demo
```

The distribution includes both the `toolcondense` Python library and CLI. Install `toolcondense[mcp]` for the MCP server and gateway, or see the [installation guide](https://akgithub2028.github.io/toolcondense/getting-started/) for other extras and source installation.

The demo runs locally with synthetic inputs. To try it on your own output, pass a file or pipe text to the CLI.

```bash
toolcondense compress orders.json --query "Which orders were refunded?" --max-tokens 400 --stats
```

In Python, use `ToolCompressor` at the point where your application sends a tool response back to the model.

```python
from toolcondense import ToolCompressor

raw_output = "INFO heartbeat\n" * 200 + "ERROR Disk full on /data\n"
compressor = ToolCompressor(max_tokens=128)
result = compressor.compress(raw_output, query="disk full")

print(result.text)
if result.ref:
    original = compressor.expand(result.ref)
    assert original == raw_output
```

> [!NOTE]
> Your agent receives a shorter extract, which can omit details. If your application needs to retrieve the full response later, keep the expansion store available and expose retrieval to the agent when appropriate.

## Project scope

ToolCondense sits between a tool and the agent that reads its output. Your application continues to run the tools, choose the model, and manage the conversation. The core package provides format detection, content-aware extraction, relevance scoring, and optional retrieval of the original response.

```mermaid
flowchart LR
    raw["Raw tool response"] --> compress["ToolCondense"]
    compress -->|Short extract| agent["Agent context"]
    compress -.->|Store original when enabled| store["Full response store"]
    store -.->|Retrieve by reference| agent

    classDef input fill:#e2e8f0,stroke:#475569,color:#0f172a
    classDef process fill:#dbeafe,stroke:#1d4ed8,color:#172554
    classDef result fill:#d1fae5,stroke:#047857,color:#064e3b
    classDef storage fill:#ede9fe,stroke:#6d28d9,color:#3b0764
    class raw input
    class compress process
    class agent result
    class store storage
```

| Where to use it | Entry point |
| :-- | :-- |
| Inside a Python agent | [`ToolCompressor`, decorators, and framework adapters](docs/usage.md) |
| In a shell or script | [`toolcondense compress`](docs/cli.md) |
| With Model Context Protocol (MCP) clients | [`toolcondense serve` or the `mcp` gateway](docs/integrations/mcp.md) |
| In front of a model API | [`toolcondense proxy` for OpenAI Chat Completions or Anthropic Messages](docs/deploy/proxy.md) |

The [documentation site](https://akgithub2028.github.io/toolcondense/) covers optional extras, framework adapters, streaming input, shared storage, deployment, and publishing.

## Benchmark snapshot

In the five synthetic examples from [`benchmark.py`](benchmark.py), the combined output dropped from **37,236 to 984 estimated tokens** with a 400-token target per output. The [benchmark guide](benchmarks/README.md) explains the counting method and links to separate measurements of answer accuracy, structural fidelity, and multi-step task success.

## Further reading

- [Runnable examples](examples/) for Python tools, framework adapters, and MCP.
- [TOFB dataset](hf_dataset/README.md) and [leaderboard submission guide](leaderboard/SUBMISSION.md).
- [Kubernetes and Redis deployment](k8s/README.md) with a local load-test walkthrough.
- [Changelog](CHANGELOG.md) for changes by package version.
