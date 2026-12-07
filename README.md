# OctoKampo MCP Server

**Official remote MCP server for OctoKampo** — an Eight-Constitution (Palchejil) dietary reference engine for meals, ingredients, Korean OTC herbal formulas, and daily wellness check-ins.

[![OctoKampo MCP connector on Glama](https://glama.ai/mcp/connectors/com.octokampo/octo-kampo/badges/score.svg)](https://glama.ai/mcp/connectors/com.octokampo/octo-kampo)
[![mcptry score 92/100](https://img.shields.io/badge/mcptry-92%2F100-brightgreen)](https://mcptry.com/servers/com.octokampo/octo-kampo)
[![Official MCP Registry: com.octokampo/octo-kampo](https://img.shields.io/badge/MCP%20Registry-com.octokampo%2Focto--kampo-6f42c1)](https://registry.modelcontextprotocol.io/)

- **Website:** <https://octokampo.com>
- **Remote MCP endpoint:** `https://octokampo.com/api/mcp` (Streamable HTTP, JSON-RPC 2.0)
- **Official MCP Registry name:** `com.octokampo/octo-kampo`
- **Quality checks:** Glama connector rated **A** · mcptry **92/100** (Security A, 100/100)

## Try it in 10 seconds — no signup

1. Open **<https://octokampo.com/en/trial>**.
2. Pick your Eight-Constitution type, or take the 10-second quick estimate.
3. You get an instant trial prompt with a **trial key valid for 36 hours or 20 tool calls** to paste into your AI assistant.

Already have an OctoKampo account? Connect it to your AI assistant at **<https://octokampo.com/en/ai-connect>** to reuse your saved constitution type, excluded ingredients, and 56-day verification record.

## Tools

| Tool | Access | What it does |
| --- | --- | --- |
| `get_my_constitution_summary` | Read-only | Returns your Eight-Constitution type, daily wellness summary, and the morning condition check-in prompt. |
| `evaluate_meal_or_ingredient` | Read-only | Scores a meal, dish, restaurant or convenience-store item, or a single ingredient against your constitutional food matrix — including which toppings or garnishes to leave out and what to swap in. |
| `evaluate_otc_herbal_or_supplement` | Read-only | Checks the ingredient make-up of Korean OTC herbal granules, teas, and dietary supplements against your constitution. |
| `record_daily_meal` | Write | Logs a daily meal with its ingredients and computes the constitutional compatibility score. |
| `record_daily_condition` | Write | Records daily digestive, bowel, and sleep scores (1–10) so you can track how meals land over time. |

Every result comes back with a link to the matching detail page on octokampo.com and the reference disclaimer.

## Setup

A bearer token is required for tool calls: use the free trial key (valid 36 hours or 20 calls) from <https://octokampo.com/en/trial> or the token issued for your account at <https://octokampo.com/en/ai-connect>.

### Claude Code

```bash
claude mcp add --transport http octo-kampo https://octokampo.com/api/mcp \
  --header "Authorization: Bearer YOUR_TOKEN"
```

### Cursor, VS Code, Windsurf, Zed and other `mcp.json` clients

```json
{
  "mcpServers": {
    "octo-kampo": {
      "type": "http",
      "url": "https://octokampo.com/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_TOKEN"
      }
    }
  }
}
```

### Any other MCP client

- Transport: **Streamable HTTP**
- URL: `https://octokampo.com/api/mcp`
- Header: `Authorization: Bearer YOUR_TOKEN`
- Anonymous requests can run `initialize` and `tools/list`; anything that touches your record needs the token.

### Quick check

```bash
curl -s https://octokampo.com/api/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"curl","version":"1.0"}}}'
```

## What it is built on

OctoKampo applies Eight-Constitution (Palchejil) theory — the constitutional framework used in Korean herbal medicine — as a practical food and lifestyle reference. The engine scores dishes and single ingredients against a per-constitution food matrix, accounts for ingredients you have excluded, and follows an optional 56-day constitution-verification record built from your own meal and condition logs.

## Disclaimer

OctoKampo provides general wellness and dietary reference information based on traditional Eight-Constitution theory. It is **not** medical diagnosis, treatment, or prescription advice, and it does not replace a consultation with a licensed clinician. If you have a medical condition, are pregnant, or take prescription medication, talk to your doctor or pharmacist before changing your diet or adding herbal products.

## Links

- Website — <https://octokampo.com>
- Free trial, no signup — <https://octokampo.com/en/trial>
- Connect an account — <https://octokampo.com/en/ai-connect>
- Glama connector — <https://glama.ai/mcp/connectors/com.octokampo/octo-kampo>
- mcptry — <https://mcptry.com/servers/com.octokampo/octo-kampo>
- Official MCP Registry — `com.octokampo/octo-kampo`
