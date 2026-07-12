# GigNGo MCP Server

A public, hosted [Model Context Protocol](https://modelcontextprotocol.io) server for the [GigNGo](https://gigngo.org) local-services marketplace. AI assistants and agents can search local workers, check service availability by city, browse open tasks, and read public worker profiles — read-only, no authentication, no API key.

**Endpoint:** `https://gigngo.org/mcp` (Streamable HTTP transport)

GigNGo is a no-lead-fee local services marketplace that connects homeowners with local workers across 30 service categories in all 50 US states.

## Quick start

### Claude Code

```bash
claude mcp add --transport http gigngo https://gigngo.org/mcp
```

### Claude Desktop / other MCP clients

Add a remote server with the Streamable HTTP transport:

```json
{
  "mcpServers": {
    "gigngo": {
      "type": "http",
      "url": "https://gigngo.org/mcp"
    }
  }
}
```

### Raw JSON-RPC (curl)

```bash
# List tools
curl -s https://gigngo.org/mcp -X POST -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'

# Find handymen in Philadelphia
curl -s https://gigngo.org/mcp -X POST -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"search_local_workers","arguments":{"service":"handyman","state":"pennsylvania","city":"philadelphia"}}}'
```

## Tools

| Tool | Description |
|---|---|
| `search_local_workers` | Search public worker profiles by service, state, and optional city |
| `get_worker_profile` | Fetch one worker's public profile by slug |
| `list_service_categories` | The 30 service categories with canonical slugs |
| `check_service_availability` | Worker counts per service for a state/city |
| `browse_open_tasks` | Open (unclaimed) tasks, filterable by category and state |
| `get_platform_info` | Platform overview and coverage stats |

All results are compact JSON in a single text content block. Everything is public data only — the server exposes the same information as the REST API at `https://gigngo.org/api/v1` and the worker profile pages.

## Protocol details

- Transport: Streamable HTTP (single endpoint, POST JSON-RPC 2.0), stateless — no session IDs required
- Protocol versions: `2025-06-18`, `2025-03-26`, `2024-11-05`
- Responses are plain JSON (no SSE stream); `GET` returns 405
- Rate limit: 200 requests per 15 minutes per IP
- CORS: open (`*`) for browser-based clients

## Related

- Website: https://gigngo.org
- REST API: https://gigngo.org/api/v1 (OpenAPI spec at https://gigngo.org/api/openapi.json)
- llms.txt: https://gigngo.org/llms.txt
- Cost data: https://gigngo.org/costs — median prices computed from real jobs posted on the marketplace

## License

The server is hosted infrastructure; this repository (documentation and manifest) is MIT licensed.
