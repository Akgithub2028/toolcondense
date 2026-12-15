# Framework adapters

The adapters wrap a tool’s output path while keeping its name and input schema available to the framework. Each supports a plural helper for wrapping a tool collection.

| Framework | Import from `toolcondense.integrations` | Example |
| :-- | :-- | :-- |
| LangChain | `compress_langchain_tool` / `compress_langchain_tools` | [Wrap a LangChain tool](https://github.com/Akgithub2028/toolcondense/blob/main/examples/03_langchain_tool.py) |
| LlamaIndex | `compress_llamaindex_tool` / `compress_llamaindex_tools` | [Wrap a LlamaIndex tool](https://github.com/Akgithub2028/toolcondense/blob/main/examples/05_llamaindex_tool.py) |
| OpenAI Agents SDK | `compress_openai_agents_tool` / `compress_openai_agents_tools` | [Wrap an SDK tool](https://github.com/Akgithub2028/toolcondense/blob/main/examples/06_openai_agents_tool.py) |

Install the extra for the SDK you use, then wrap your existing tool.

```bash
python -m pip install "toolcondense[langchain]"
```

```python
from toolcondense.integrations import compress_langchain_tool

compressed_search = compress_langchain_tool(
    search_tool,
    max_tokens=400,
    query_from=lambda query, **kwargs: query,
)
```

Replace `search_tool` with your existing LangChain tool. The `query_from` callable should match the tool’s input arguments. With LlamaIndex, the adapter compresses the model-facing `ToolOutput.content` and preserves the tool’s raw output. With the OpenAI Agents SDK, it wraps the invocation callback on a function tool.
