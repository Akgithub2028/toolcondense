# MCP

Install the MCP extra from PyPI.

```bash
python -m pip install "toolcondense[mcp]"
```

## Standalone server

Use `toolcondense serve` as the command for a standalone stdio server. It exposes `compress` and `expand_tool_output`.

## Gateway

To front an existing stdio MCP server, run the gateway and pass the upstream executable and arguments after `--`.

```bash
toolcondense mcp --max-tokens 400 -- command-for-your-mcp-server
```

The Python integrations also provide `compressing_call_tool` and `compress_tool_result` for wrapping an MCP client session or handling an individual result. [See the gateway example.](https://github.com/Akgithub2028/toolcondense/blob/main/examples/08_mcp_gateway.py)

For the standalone server, expansion references are scoped to its configured store. Keep the server running while clients use references from the default in-memory store.
