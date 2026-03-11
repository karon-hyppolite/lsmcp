# lsmcp

`lsmcp` is an MCP server that exposes Language Server Protocol and code indexing tools for multi-language codebases.

## What it does

- Starts an MCP server backed by a language preset or custom LSP command
- Exposes tools for hover, definitions, references, diagnostics, rename, formatting, and completions
- Builds a symbol index for fast project-wide search and overview tools
- Supports memory and filesystem helper tools for MCP clients
