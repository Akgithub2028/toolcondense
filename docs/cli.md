# Command line

```bash
toolcondense demo
toolcondense version
toolcondense compress page.html --query "rate limits" --max-tokens 400
toolcondense compress --type json --no-footer --stats < orders.json
```

`compress` writes the extract to standard output and sends `--stats` to standard error. Use `--no-footer` when another program will consume the text. A reference produced by a one-shot CLI process uses that process’s local store.

## Command reference

| Command | Use it to |
| :-- | :-- |
| `compress [file]` | Compress a file or standard input. Use `-q` for a relevance query and `-m` for the token target. |
| `demo` | Run the synthetic examples and print token savings. |
| `serve` | Start the [standalone MCP server](integrations/mcp.md). |
| `mcp -- <command>` | Wrap an existing [stdio MCP server](integrations/mcp.md#gateway). |
| `proxy` | Start an [HTTP proxy](deploy/proxy.md) for tool responses. |
| `version` | Print the installed package version. |
