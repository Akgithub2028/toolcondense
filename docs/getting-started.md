# Get started

ToolCondense is published on [PyPI](https://pypi.org/project/toolcondense/) and requires Python 3.9 or later. The package includes both the Python library and the `toolcondense` command.

```bash
python -m venv .venv
```

=== "macOS / Linux"

    ```bash
    source .venv/bin/activate
    python -m pip install toolcondense
    toolcondense demo
    ```

=== "Windows PowerShell"

    ```powershell
    .venv\Scripts\Activate.ps1
    python -m pip install toolcondense
    toolcondense demo
    ```

## Compress your first output

```python
from toolcondense import ToolCompressor

raw = "INFO heartbeat\n" * 200 + "ERROR Disk full on /data\n"
compressor = ToolCompressor(max_tokens=128)
result = compressor.compress(raw, query="What caused the write failure?")

print(result.text)
if result.ref:
    assert compressor.expand(result.ref) == raw
```

The extract contains the error line. Use `result.saved_tokens` to inspect the savings or `result.compressed` to distinguish compression from a pass-through.

## Optional extras

Add an extra with `python -m pip install "toolcondense[tokens]"`, replacing `tokens` with the feature you need.

| Extra | Adds |
| :-- | :-- |
| `tokens` | Token counts using the `cl100k_base` tokenizer when available. The package otherwise estimates counts from text length. |
| `langchain`, `llamaindex`, `openai-agents` | The corresponding framework SDK for a tool adapter. |
| `mcp` | The stdio server and gateway. |
| `embeddings` | Local embedding models for semantic relevance scoring. |
| `redis`, `s3` | Clients for the corresponding shared expansion store. |

## Install from source

To work on the project, clone the repository and install the local checkout in editable mode.

```bash
git clone https://github.com/Akgithub2028/toolcondense.git
cd toolcondense
python -m pip install -e .
```

Continue with the [Python library](usage.md), [CLI](cli.md), or [MCP](integrations/mcp.md) guide.
