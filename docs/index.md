---
hide:
  - navigation
  - toc
---

<div class="tc-hero">
  <div class="tc-hero-copy">
    <h1>ToolCondense</h1>
    <p class="tc-lede">Shorter tool outputs for LLM agents.</p>
    <p>A Python library and CLI for compressing JSON, HTML, tables, logs, and text before a tool response enters the model’s context. Install it from <a href="https://pypi.org/project/toolcondense/">PyPI</a>.</p>
    <div class="tc-actions">
      <a href="./getting-started/" class="md-button md-button--primary">Get started</a>
      <a href="./usage/" class="md-button">Python guide</a>
    </div>
  </div>
  <figure class="tc-example">
    <figcaption>Query-aware log compression</figcaption>
    <div class="tc-example-label">Query</div>
    <pre><code>What caused the write failure?</code></pre>
    <div class="tc-example-label">Extract</div>
    <pre><code>INFO heartbeat  (x200)
ERROR Disk full on /data</code></pre>
    <p>Supply a query to prioritize relevant lines. Store the original when your agent needs to retrieve it later.</p>
  </figure>
</div>

## Find your integration

<div class="tc-cards" markdown>

- [Python library](usage.md)<br>
  Wrap a tool, set a relevance query, and recover full responses by reference.

- [Command line](cli.md)<br>
  Compress a file or standard input and view token savings.

- [MCP](integrations/mcp.md)<br>
  Run a standalone compression server or sit in front of an existing MCP server.

- [HTTP proxy](deploy/proxy.md)<br>
  Compress tool messages in OpenAI Chat Completions and Anthropic Messages requests.

</div>

## Project scope

ToolCondense operates at the boundary where a tool returns data to your agent. Your existing application continues to run tools, choose the model, and manage the conversation. The standard library is sufficient for the core package, and optional extras add framework adapters, a tokenizer, embeddings, and shared storage.

Use the [benchmark guide](benchmarks.md) to evaluate token savings, answer accuracy, and structured-output recovery for your workload.
