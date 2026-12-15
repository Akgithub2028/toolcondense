# Integration drafts

[Project overview](../README.md) · [Usage guide](../docs/integrations/frameworks.md)

This directory contains draft submissions for listing or integrating ToolCondense in other projects. For code you can use directly, start with the [package adapters](../toolcondense/integrations/) or the [runnable examples](../examples/).

| Target | Integration | Draft |
| :-- | :-- | :-- |
| MCP ecosystem | List the standalone server or use the gateway to compress an upstream tool result. | [Registry and list entry](mcp-registry-entry.md) |
| LlamaIndex | Compress the text an agent reads from a LlamaIndex tool result. | [LlamaIndex integration draft](llamaindex-pr.md) |
| LangChain | Wrap a LangChain tool while preserving its name and argument schema. | [LangChain integration draft](langchain-pr.md) |

The package also includes an [OpenAI Agents SDK example](../examples/06_openai_agents_tool.py).
