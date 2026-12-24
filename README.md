# @pipeworx/sg-elitigation

Singapore court judgments published by the Singapore Courts on eLitigation: read a judgment by neutral citation, search the judgment text, and list the newest decisions (Supreme Court and State Courts).

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 6331+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `sg_elitigation_get(citation, max_chars?, offset?)` — one judgment by neutral citation (for example "[2024] SGCA 1"): court, case numbers, parties, coram, dates, catchwords and the numbered judgment text, read in pages with next_offset, plus the web and PDF links.
- `sg_elitigation_search(query, year?, sort?, page?)` — full-text search of published judgments (exact phrases, AND / OR / NOT, wildcards); 10 per page with citation, case name, decision date, case number, catchwords and the total found.
- `sg_elitigation_recent(year?, page?)` — newest published judgments first, optionally within one year.

## Auth

Keyless.

## Data sources

- Singapore Courts, eLitigation judgments (Supreme Court and State Courts). Only judgments the courts publish there are available; unreported decisions and Singapore statutes (a separate site) are not. Text is as published and subject to the court's editorial corrections and redaction.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "sg-elitigation": {
      "url": "https://gateway.pipeworx.io/sg-elitigation/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/sg-elitigation/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/sg-elitigation/mcp?meta=1` lists this pack's tools plus **up to 49 shared Pipeworx tools** (49 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/sg-elitigation/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 6331+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/sg_elitigation_get \
  -H 'Content-Type: application/json' \
  -d '{"citation":"[2024] SGCA 1","max_chars":3000}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/sg_elitigation_get`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-sg-elitigation` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/sg-elitigation/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "sg-elitigation": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-sg-elitigation"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Sg Elitigation data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
