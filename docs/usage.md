# Python library

[`ToolCompressor`](https://github.com/Akgithub2028/toolcondense/blob/main/toolcondense/core.py) accepts text, bytes, or a Python object and works with a text representation. Outputs that fit the token target pass through without a reference. For larger outputs, the compressor detects their format, applies a format-specific strategy, and ranks candidate passages or records against the query when one is supplied. You can override detection with `content_type="json"`, `"html"`, `"tabular"`, `"logs"`, or `"text"`.

| Input | What the compressor does |
| :-- | :-- |
| JSON | Samples records and shortens values while aiming to retain useful structure. |
| HTML | Extracts readable content and drops markup such as scripts, navigation, and footers. |
| Tables | Keeps the header and selects rows within the available budget. |
| Logs | Collapses repeated lines and prioritizes warnings, errors, and query matches. |
| Plain text | Selects relevant passages and can keep surrounding context. |

### Wrap a tool

Use `@compressed_tool` to return compressed text from an existing Python tool. A `query_from` callable can extract the relevance query from its arguments.

```python
from pathlib import Path

from toolcondense import compressed_tool

@compressed_tool(max_tokens=400, query_from=lambda path, topic: topic)
def read_report(path: str, topic: str) -> str:
    return Path(path).read_text(encoding="utf-8")
```

Use `query_scope("refund status")` to set a query for several wrapped calls. An explicit `query_from` result takes precedence. Use `return_result=True` to get token counts and the reference alongside the compressed text.

### Retrieve the full response

`CompressionResult.ref` is available when the compressor stores an original. Use `compressor.expand(ref)` to retrieve it or pass `start` and `length` to read a slice. The default store is a bounded in-memory cache. Use `store=None` to disable storage or `add_footer=False` to omit the reference footer from returned text.

For function-calling agents, register `compressor.expand_tool_spec(style="openai")` or use `style="anthropic"`. Dispatch expansion calls to `compressor.handle_expand(ref, start=start, length=length)`. [See the complete expansion example.](https://github.com/Akgithub2028/toolcondense/blob/main/examples/04_expand_tool.py)

> [!TIP]
> Reuse the same compressor across tools that share expansion. When requests can land on different workers, configure a shared `FileStore`, `RedisStore`, or `S3Store`. An evicted or expired reference can no longer be expanded.

### Optional scoring and streaming

- `EmbeddingScorer` makes relevance semantic. Supply an `embed(texts)` callable or use the local model support from `toolcondense[embeddings]`.
- `LLMDistiller` accepts a `complete(prompt)` callable that returns text for applications that want model-generated summaries. The default `ToolCompressor` uses extractive strategies.
- `compress_stream` incrementally selects from an iterable of text or bytes and returns a final extract. It uses bounded selection buffers and favors lines that share query terms. [See the large-log example.](https://github.com/Akgithub2028/toolcondense/blob/main/examples/07_streaming.py)

See [framework adapters](integrations/frameworks.md) for SDK-specific examples.
