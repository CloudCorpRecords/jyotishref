# jyotishref

Search a published Vedic astrology reference corpus: effects, factors, yogas, placements. jyotishref is a local forwarding client for the hosted MCP service at mcp.jeeva-jyotish.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`search_effects`** — Search the Jeeva Jyotish corpus of classical Vedic astrology (Jyotish) effects by keyword or question. Required: `query`.
- **`lookup_combination`** — Look up what a specific placement means, e.g. Required: `graha`.
- **`get_factor`** — Fetch the full reference record for a factor by its slug, including all effects and a source.url citation. Required: `slug`.
- **`get_yoga`** — Fetch the full reference record for a named yoga (Configuration) by its slug, including its component factors, all effects and a source.url citation. Required: `slug`.
- **`get_placement`** — Fetch the full reference record for a per-lagna placement (Bhrigu Samhita) by its slug — e.g. Required: `slug`.
- **`list_life_domains`** — List the 14 Jyotish life domains the effects are organised by.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/jyotishref mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "jyotishref": {
      "command": "npx",
      "args": ["-y", "@reneturcios/jyotishref", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/jyotishref
docker run --rm ghcr.io/cloudcorprecords/jyotishref search_effects '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
jyotishref search_effects '{"query":"test query"}'
jyotishref lookup_combination '{"graha":"SUN"}'
jyotishref --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://mcp.jeeva-jyotish.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so jyotishref sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `jyotishref error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 6 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
