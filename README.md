# CodeLens Graph

> Local-first code graph engine, MCP server, and interactive call-graph diagram studio. Parses source code directly into SQLite + live React Flow/ELK diagrams and Mermaid exports—zero cloud DB, zero Docker.

[![License](https://img.shields.io/badge/license-MIT-black.svg?style=flat-square)](LICENSE)
![Node](https://img.shields.io/badge/node-%3E%3D22.16-black.svg?style=flat-square)
![Storage](https://img.shields.io/badge/storage-SQLite%20WAL%20%2B%20FTS5-black.svg?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-Antigravity%20%7C%20Claude%20%7C%20Codex-black.svg?style=flat-square)
![Docker](https://img.shields.io/badge/docker-none-black.svg?style=flat-square)
![Status](https://img.shields.io/badge/status-active%20dev-black.svg?style=flat-square)

## Why CodeLens Graph

- **Deterministic parsing** — local AST extraction via Tree-sitter, with an optional SCIP overlay for compiler-accurate references.
- **Single-file store** — everything lives in one SQLite database (WAL + FTS5). No server, no cloud DB.
- **Built-in diagram UI** — explore call graphs interactively instead of reading raw JSON.
- **Compact MCP responses** — token-efficient answers for AI coding agents.
- **Zero cloud billing** — runs entirely on your machine. No Docker required.

## Planned Features

- 8+ languages via Tree-sitter grammars
- Optional `--scip` overlay that preserves framework edges
- Incremental SHA-256 content-hash sync
- Interactive `@xyflow/react` + ELKjs diagram studio
- Export to Mermaid, SVG, PNG, and JSON
- stdio MCP server for Antigravity, Claude, and Codex

## Architecture Overview

```
packages/core   Parsers, graph model, SQLite store, query engine
packages/cli    `clg` command-line interface and MCP server entry
packages/ui     React Flow + ELKjs diagram studio
```

## Planned CLI Commands

| Command | Purpose |
| --- | --- |
| `clg census` | Survey the repo: languages, file counts, sizes |
| `clg index` | Full parse of the repo into the SQLite graph |
| `clg sync` | Incremental re-index of changed files (SHA-256) |
| `clg status --ui` | Show index status; optionally open the diagram studio |
| `clg explore` | Browse symbols and the graph interactively |
| `clg callers <symbol>` | List functions that call a symbol |
| `clg callees <symbol>` | List functions a symbol calls |
| `clg impact <symbol>` | Transitive blast radius of changing a symbol |
| `clg affected` | Symbols and files affected by the current diff |
| `clg export` | Export diagrams as Mermaid / SVG / PNG / JSON |
| `clg serve --mcp` | Start the stdio MCP server |

## License

[MIT](LICENSE)
