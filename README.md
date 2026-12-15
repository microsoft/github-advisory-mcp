# Microsoft GitHub Advisory MCP Server

MCP server for querying GitHub Security Advisories from a local clone of [`github/advisory-database`](https://github.com/github/advisory-database).

## Architecture

![Microsoft GitHub Advisory MCP Server Architecture](docs/diagrams/architecture.png)

*Editable source: [docs/diagrams/architecture.drawio](docs/diagrams/architecture.drawio) ([SVG](docs/diagrams/architecture.svg)).*

## Quick Start (VS Code + GitHub Copilot)

1. **Clone and build:**
   ```bash
   git clone https://github.com/microsoft/github-advisory-mcp.git
   cd github-advisory-mcp
   npm install
   npm run build
   ```
2. **Reload VS Code** — `.vscode/mcp.json` is pre-configured to launch `dist/index.js` over `stdio` and auto-clone `external/advisory-database` (~370K JSON files; ~35K reviewed served) on first tool call.
3. **Try it in Copilot Chat:**
   ```text
   Find high-severity npm advisories related to express
   Get details for GHSA-jc85-fpwf-qm7x
   ```

> **Optional manual pre-clone:** `git clone --depth=1 https://github.com/github/advisory-database.git external/advisory-database` (or `./scripts/setup-advisory-database.sh` on Linux/macOS).

## Running the Server

**stdio mode** (default for VS Code / local MCP clients):
```bash
ADVISORY_REPO_PATH=./external/advisory-database node dist/index.js
```

**HTTP streaming mode** (MCP on `:18006`, local REST API on `:18005`):
```powershell
.\Start.ps1
# or manually:
MCP_PORT=18006 ADVISORY_API_PORT=18005 ADVISORY_REPO_PATH=./external/advisory-database node dist/http-server.js
```

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `ADVISORY_REPO_PATH` | `./external/advisory-database` | Path to cloned `advisory-database` repo |
| `MCP_PORT` | `18006` | Port for MCP HTTP streaming server |
| `ADVISORY_API_PORT` | `18005` | Port for local Express REST API |
| `ADVISORY_API_HOST` | `127.0.0.1` | Host for local REST API |
| `ADVISORY_API_BASE` | `http://localhost:18005` | Base URL MCP tools use to call local API |
| `ADVISORY_REFRESH_ON_START` | `true` | Run `git pull` on startup (`false` to skip) |

## MCP Tools

All tool inputs are validated with Zod schemas; database access is read-only.

### `list_advisories`

List and filter security advisories.

- **Parameters:** `ghsa_id`, `cve_id`, `ecosystem` (`npm`, `pip`, `maven`, `go`, `composer`, etc.), `severity` (`low`, `medium`, `high`, `critical`, `unknown`), `cwes` (comma-separated), `is_withdrawn`, `affects` (package name), `published` / `updated` (date or range), `per_page` (1–100), `sort` (`updated`, `published`), `direction` (`asc`, `desc`).
- **Example:**
  ```json
  { "ecosystem": "npm", "severity": "critical", "per_page": 10 }
  ```

### `get_advisory`

Get full details (summary, description, CVEs, CWEs, affected versions, references) for a specific advisory.

- **Parameters:** `ghsa_id` (required, e.g. `GHSA-jc85-fpwf-qm7x`).

### `semantic_search` *(optional prototype)*

Hybrid MiniLM ONNX embeddings + BM25 search over reviewed advisories. Build the local index once (`node dist/semantic/build-index.js`) and it loads lazily on first call. See [docs/semantic-search-design.md](docs/semantic-search-design.md).

## Testing

```bash
npx vitest run test/unit   # fast, hermetic unit tests (82 tests across 9 files; default `npm test`)
npm run test:e2e           # end-to-end HTTP MCP + REST API tests (needs advisory DB)
npm run test:integration   # Azure OpenAI AI SDK integration tests (requires Azure credentials)
```

## Documentation

- [HTTP REST & MCP JSON-RPC recipes](docs/http-api.md) — direct `curl`/PowerShell requests, session init, `tools/list`, `tools/call`
- [Correlating advisories with code](docs/advisory-code-correlation.md) — pairing with a code-search MCP
- [Integration & HTTP rate limiting](docs/integration.md) — driving the server from external clients (Python example) and hardening HTTP mode
- [Semantic search design](docs/semantic-search-design.md) & [index distribution](docs/semantic-index-distribution.md)
- [Agent & contributor guide](AGENTS.md)

## Troubleshooting

- **First query is slow:** Cold start builds the in-memory index over ~35K reviewed advisories; subsequent queries are fast. Use `ecosystem` and `per_page` to keep responses compact.
- **Clone fails / corporate network:** Pre-clone manually with `git clone --depth=1 https://github.com/github/advisory-database.git external/advisory-database` or point `ADVISORY_REPO_PATH` at an existing clone.
- **`EADDRINUSE` on `18005` / `18006`:** Override `ADVISORY_API_PORT` and `MCP_PORT`, or stop the process holding the port.
- **Tools not visible in VS Code Copilot:** Run `npm run build` (verify `dist/index.js` exists), confirm `.vscode/mcp.json` is present, and reload the VS Code window.

## Contributing

This project does not accept external contributions (pull requests) at this time. Only verified committers from the Microsoft GitHub organization may contribute code.

If you would like to get involved:

- **Report bugs or request features** by [opening an issue](https://github.com/microsoft/github-advisory-mcp/issues/new)
- **Reach out to the maintainers** at [opencode@microsoft.com](mailto:opencode@microsoft.com)

See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

## Trademarks

This project may contain trademarks or logos for projects, products, or services. Authorized use of Microsoft trademarks or logos is subject to and must follow [Microsoft's Trademark & Brand Guidelines](https://www.microsoft.com/en-us/legal/intellectualproperty/trademarks/usage/general). Use of Microsoft trademarks or logos in modified versions of this project must not cause confusion or imply Microsoft sponsorship. Any use of third-party trademarks or logos are subject to those third-party's policies.
