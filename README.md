<p align="center">
  <img src="assets/logo.png" width="240" alt="blood-mcp-kit logo" />
</p>

<p align="center">
  <img src="assets/banner.svg" width="920" alt="blood-mcp-kit banner" />
</p>

<p align="center">
  <img src="assets/pulse.svg" width="920" alt="" />
</p>

<p align="center">
  <strong>A local Model Context Protocol server written in Blood.</strong><br />
  Four sandboxed tools over stdio, ready for any MCP client.
</p>

<p align="center">
  <img alt="Blood 0.0.26" src="https://img.shields.io/badge/Blood-0.0.26-c4122f?style=for-the-badge" />
  <img alt="MCP stdio" src="https://img.shields.io/badge/MCP-stdio-1a0c10?style=for-the-badge" />
  <img alt="License MIT for Blood" src="https://img.shields.io/badge/runtime-Blood-6d0718?style=for-the-badge" />
</p>

<p align="center">
  <img src="assets/tools.svg" width="920" alt="search_files, validate_json, inspect_gguf, query_notes" />
</p>

`blood-mcp-kit` speaks newline-delimited JSON-RPC on stdio. An MCP client can search files, validate JSON, inspect a GGUF header, and keep notes in SQLite. File tools stay under `--root` (or `MCPKIT_ROOT`, default `.`). Absolute paths and `..` are rejected. Notes live in `<root>/.mcpkit/notes.db`.

Blood is pre-alpha, with no backward compatibility before 1.0. Its cryptography and TLS packages are unaudited.

<p align="center">
  <img src="assets/handshake.svg" width="920" alt="MCP handshake: initialize, initialized, tools/list, tools/call" />
</p>

<p align="center">
  <img src="assets/sandbox.svg" width="920" alt="Sandboxed root, rejected parent paths, local notes database" />
</p>

## Tools

| Tool | What it does |
|---|---|
| `search_files` | Find a text query in UTF-8 files under the server root |
| `validate_json` | Check a JSON document against a small JSON Schema subset |
| `inspect_gguf` | Read a GGUF model header: architecture, name, metadata keys, tensors |
| `query_notes` | Add, list, or search notes in a local SQLite database |

`validate_json` supports `type`, `enum`, `minLength` / `maxLength`, `minimum` / `maximum`, `required`, `properties`, `additionalProperties`, `minItems` / `maxItems`, and `items`.

## Setup

Linux x86-64 needs glibc 2.27+ and Clang 16+.

```sh
curl -fsSL https://raw.githubusercontent.com/anomalyco/blood/HEAD/tools/install/install.sh -o /tmp/blood-install.sh
# inspect the script, then:
sh /tmp/blood-install.sh --version 0.0.26
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

The installer verifies the release archive SHA-256 before unpacking into `~/.blood`.

## Build and test

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood test
blood build
```

`blood build` writes the `mcpkit` binary in the project root.

## Run the server

```sh
./mcpkit --root .
```

Point an MCP client at that command:

```json
{
  "mcpServers": {
    "blood-mcp-kit": {
      "command": "/absolute/path/to/mcpkit",
      "args": ["--root", "/absolute/path/to/workspace"]
    }
  }
}
```

The handshake uses protocol `2025-11-25`: send `initialize`, then `notifications/initialized`, then `tools/list` or `tools/call`. Each message is one JSON object per line.

## Sample requests and replies

Initialize:

```json
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"smoke","version":"1.0"}}}
```

```json
{"jsonrpc":"2.0","result":{"protocolVersion":"2025-11-25","capabilities":{"tools":{}},"serverInfo":{"name":"blood-mcp-kit","version":"0.1.0"}},"id":1}
```

Then:

```json
{"jsonrpc":"2.0","method":"notifications/initialized"}
{"jsonrpc":"2.0","id":2,"method":"tools/list"}
```

Search this README:

```json
{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"search_files","arguments":{"query":"inspect_gguf","path":"README.md","max_hits":5}}}
```

Inspect the included GGUF fixture:

```json
{"jsonrpc":"2.0","id":5,"method":"tools/call","params":{"name":"inspect_gguf","arguments":{"path":"fixtures/tiny.gguf"}}}
```

```json
{"jsonrpc":"2.0","result":{"content":[{"type":"text","text":"{\"path\":\"fixtures/tiny.gguf\",\"status\":\"ok\",\"version\":3,\"tensor_count\":0,\"kv_count\":2,\"architecture\":\"llama\",\"name\":\"tiny-test\",\"tensors\":[],\"keys\":[\"general.architecture\",\"general.name\"]}"}],"structuredContent":{"path":"fixtures/tiny.gguf","status":"ok","version":3,"tensor_count":0,"kv_count":2,"architecture":"llama","name":"tiny-test","tensors":[],"keys":["general.architecture","general.name"]}},"id":5}
```

Validate JSON:

```json
{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"validate_json","arguments":{"instance":"{\"name\":\"Ada\"}","schema":"{\"type\":\"object\",\"properties\":{\"name\":{\"type\":\"string\"}},\"required\":[\"name\"]}"}}}
```

```json
{"jsonrpc":"2.0","result":{"content":[{"type":"text","text":"{\"ok\":true,\"errors\":[]}"}],"structuredContent":{"ok":true,"errors":[]}},"id":4}
```

A path that leaves the root is returned as a tool error:

```json
{"jsonrpc":"2.0","id":8,"method":"tools/call","params":{"name":"inspect_gguf","arguments":{"path":"../secret.gguf"}}}
```

```json
{"jsonrpc":"2.0","result":{"content":[{"type":"text","text":"inspect_gguf rejected the path"}],"isError":true},"id":8}
```

## Project layout

| Path | Role |
|---|---|
| `assets/logo.png` | Project mark |
| `assets/*.svg` | Animated README graphics |
| `main.blood` | CLI entry, SQLite open, stdio MCP loop |
| `catalog.blood` | Tool names, descriptions, and input schemas |
| `dispatch.blood` | Decode `tools/call` arguments and return structured results |
| `search.blood`, `schema.blood`, `gguf_tool.blood`, `notes.blood` | The four tools |
| `sandbox.blood` | Root-relative path checks |
| `fixtures/tiny.gguf` | 128-byte GGUF v3 file used by tests and the sample above |

## Project commands

```sh
blood check
blood lint
blood test
blood build
./mcpkit --root .
```
