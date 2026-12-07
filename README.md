# OctoKampo MCP Server (`com.octokampo/octo-kampo`)

Official remote MCP (Model Context Protocol) server for **OctoKampo** — a constitutional diet, ingredient compatibility, and daily wellness self-care reference engine based on Eight-Constitution theory.

- **Website:** https://octokampo.com
- **Instant 36-Hour Free Trial (No Signup):** https://octokampo.com/en/trial
- **Remote MCP Endpoint:** `https://octokampo.com/api/mcp` (Streamable HTTP / JSON-RPC 2.0)

## Available Tools

1. `get_my_constitution_summary` *(Read-Only)*: Retrieve the user's Eight-Constitution type, daily wellness summary, and morning condition check-in prompt.
2. `evaluate_meal_or_ingredient` *(Read-Only)*: Check how meals, dishes, or individual ingredients align with the user's constitutional food matrix.
3. `evaluate_otc_herbal_or_supplement` *(Read-Only)*: Evaluate ingredient properties of OTC herbal formulas, teas, and supplements for wellness reference.
4. `record_daily_meal`: Log daily meals and compute constitutional compatibility scores.
5. `record_daily_condition`: Record daily digestive, sleep, and wellness scores (1–10 scale).

## Quick Start (Claude Desktop / Cursor / MCP Clients)

1. Generate a free 36-hour trial API key (no signup required) at **https://octokampo.com/en/trial**.
2. Add the remote MCP server configuration to your client:

```json
{
  "mcpServers": {
    "octokampo": {
      "url": "[https://octokampo.com/api/mcp](https://octokampo.com/api/mcp)",
      "headers": {
        "Authorization": "Bearer YOUR_OCTOKAMPO_TOKEN"
      }
    }
  }
}
```

## Wellness Disclaimer
OctoKampo provides general dietary and lifestyle reference information based on traditional Eight-Constitution theory. It does not provide medical diagnosis, treatment, or prescription advice.
