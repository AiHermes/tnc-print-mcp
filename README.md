# Normalni Tsiny Print Calculator MCP

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Live](https://img.shields.io/badge/status-live-brightgreen)](https://tnc.com.ua/api/mcp)

Public **Model Context Protocol** server for instant offset newspaper printing quotes from [Normalni Tsiny](https://tnc.com.ua) — a printing house in Kharkiv, Ukraine, est. 2001.

> Lets AI agents (Claude, ChatGPT, Cursor, etc.) quote newspaper / leaflet print jobs without scraping the website.

## Endpoint

```
https://tnc.com.ua/api/mcp
```

- **Transport**: JSON-RPC 2.0 over HTTPS
- **Auth**: none (public, free)
- **Rate**: unmetered for normal use

## What it knows

Two offset presses run at the shop:

| Press | Type | Modes | Speed |
|---|---|---|---|
| **POG-60** | Sheet-fed B&W offset | A3 (4 pages) / A4 (8 pages), 1+1 or 2+1 colours | ~20 000 newspapers/hour |
| **CityLine Express 35** | Web-fed colour offset | A3 (4/8/16 pages) / A4 (8/16/32 pages), 1+1 / 2+1 / 4+1 / 4+4 | ~35 000 newspapers/hour |

Prices are returned in **UAH** (Ukrainian hryvnia) and include paper, ink, labour and setup. Delivery is **not** included.

## Tools

### `list_calculator_options`

Lists valid `(format × pages × colours × quantity)` combinations for a press. Call this first to know what arguments `calculate_print_price` will accept.

**Input**: `{ "type": "bw" | "color" }`

### `calculate_print_price`

Returns total price and order weight for a print run.

**Input**:
```json
{
  "type": "bw" | "color",
  "format": "A3" | "A4",
  "pages": 4,
  "colors": "1+1" | "2+1" | "4+1" | "4+4",
  "quantity": 5000
}
```

**Output**:
```json
{
  "input": { ... },
  "price_uah": 19444,
  "weight_kg": 68,
  "note": "Price covers paper, ink, labor and setup. Delivery NOT included. For exact quote on volumes >10 000 or special paper, contact anna@tnc.com.ua.",
  "breakdown": { "paperCost": 2620, "inkCost": 418, "laborCost": 800, "setupCost": 5000, ... }
}
```

Prices are read live from shop settings — they stay accurate when paper/ink prices change.

### `get_machines_info`

Returns the specs table above as JSON.

## Connect

### Claude Desktop / Claude Code

Add to `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) or via `claude mcp add`:

```json
{
  "mcpServers": {
    "tnc-print": {
      "url": "https://tnc.com.ua/api/mcp",
      "transport": "http"
    }
  }
}
```

### Direct JSON-RPC

```bash
# initialize
curl -X POST -H "Content-Type: application/json" https://tnc.com.ua/api/mcp \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{}}}'

# list tools
curl -X POST -H "Content-Type: application/json" https://tnc.com.ua/api/mcp \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'

# get a quote: 5000 copies, A3, 4 pages, full colour
curl -X POST -H "Content-Type: application/json" https://tnc.com.ua/api/mcp \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"calculate_print_price","arguments":{"type":"color","format":"A3","pages":4,"colors":"4+4","quantity":5000}}}'
```

## Example

> *User to Claude*: "How much would 5 000 colour newspapers cost, A3 4 pages?"
>
> *Claude calls* `calculate_print_price` → **19 444 UAH ≈ 470 USD, 68 kg**.

## Source

The MCP implementation lives inside the main TNC website (Next.js 15) — `src/lib/mcp.ts` for the JSON-RPC handler, `src/app/api/mcp/route.ts` for the HTTP route. This repo is **documentation only**; the running endpoint is the source of truth.

## License

MIT — see [LICENSE](LICENSE).

## Contact

- General: anna@tnc.com.ua
- Technical / MCP issues: open a GitHub issue in this repo
