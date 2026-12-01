# Telehealth near me — MCP server

[![mcptry](https://mcptry.com/badge/pro.telehealthnearme/telehealth-compare)](https://mcptry.com/servers/pro.telehealthnearme/telehealth-compare)
[![M8ven Score](https://m8ven.ai/badge/mcp/x1native-code-telehealthnearme-mcp-25xuoc)](https://m8ven.ai/mcp/x1native-code-telehealthnearme-mcp-25xuoc?s=readme)

Public, read-only [Model Context Protocol](https://modelcontextprotocol.io) server for comparing **U.S. online telehealth programs** (English and Spanish): GLP-1 weight loss (semaglutide, tirzepatide), men's health (TRT, ED, hair loss), longevity (sermorelin, NAD+, glutathione) and women's health (menopause/HRT, hair loss).

- **Endpoint:** `https://telehealthnearme.pro/mcp`
- **Transport:** Streamable HTTP (stateless JSON-RPC)
- **Auth:** none — free, no API key
- **Official MCP Registry:** `pro.telehealthnearme/telehealth-compare` (v1.2.0)
- **Website:** https://telehealthnearme.pro

Every value comes with its **source and check date**. Values that aren't published are `null` — never estimated. Prices are re-checked monthly against each provider's official website.

This repository holds documentation and client configs only; the server is hosted at the endpoint above.

## Tools

| Tool | What it does | Main arguments |
|---|---|---|
| `search` | Natural-language search across all specialties (English & Spanish) with deterministic state exclusion filtering | `query` (required), `category`, `language` (`en`/`es`), `state`, `limit` |
| `search_site_content` | Hybrid semantic + keyword search (Cloudflare AI Search) across all English & Spanish guides, rankings, Price Index, Billing Cycle Audit, and Fine Print Index | `query` (required), `limit` |
| `list_categories` | Specialties covered and their treatment keys | — |
| `find_programs` | Programs in a specialty, sorted by lowest advertised monthly price; filters out published state exclusions | `category` (required), `treatment`, `state`, `maxMonthlyPrice`, `legitScriptOnly`, `partnersOnly` |
| `get_program` | Full sourced record for one program: pricing notes, requirements, per-treatment links, `agentContent` context, sources | `category`, `id`, `state` |
| `compare_programs` | Side-by-side comparison of 2–5 programs in the same specialty (excludes standalone/restricted offers) | `category`, `ids`, `state` |
| `calculate_true_cost` | Projects all-in total cost over 1–36 months from published prices only (intro, ongoing, membership, visit fee, TRT labs; never estimated) | `category`, `id`, `treatment`, `months`, `state` |
| `check_fine_print` | Primary-sourced T&C & contractual dossier: 28 vs 30-day billing cycle, cancellation window, refund policy, card descriptor, arbitration, Transparency Score (0–100) | `id` (required) |

All tools are read-only (`readOnlyHint: true`).

**Categories:** `glp-1-weight-loss`, `mens-health-hormones`, `longevity-peptides`, `womens-health`, `reproductive-health`.

## Connect

**Claude Code**

```bash
claude mcp add --transport http telehealthnearme https://telehealthnearme.pro/mcp
```

**Claude Desktop** — add to `claude_desktop_config.json` ([example](claude_desktop_config.json)), or add it as a custom connector with the URL above:

```json
{
  "mcpServers": {
    "telehealthnearme": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://telehealthnearme.pro/mcp"]
    }
  }
}
```

**Cursor** — `~/.cursor/mcp.json` ([example](cursor-mcp.json)):

```json
{ "mcpServers": { "telehealthnearme": { "url": "https://telehealthnearme.pro/mcp" } } }
```

**VS Code** — `.vscode/mcp.json` ([example](vscode-mcp.json)):

```json
{ "servers": { "telehealthnearme": { "type": "http", "url": "https://telehealthnearme.pro/mcp" } } }
```

**Any HTTP client** — see [curl.sh](curl.sh).

## Example prompts

- "Cheapest tirzepatide program that ships to Texas, under $200 a month"
- "What does Found Health really cost for semaglutide over 12 months?"
- "Does Found bill every 28 days? Check Direct Meds cancellation policy and card descriptor"
- "Online TRT clinic that avoids routine estrogen blockers"
- "Programa GLP-1 en español en Estados Unidos sin seguro médico (Texas)"
- "How to check if online peptide therapy is legit"
- "Compare Henry Meds and Hone Health for TRT"

## Example response (`find_programs`, trimmed)

```json
{
  "category": "GLP-1 & Metabolic Weight Loss",
  "count": 4,
  "programs": [
    {
      "id": "coreage-rx",
      "name": "CoreAge Rx",
      "monthlyPrices": { "semaglutide": 79, "tirzepatide": 129 },
      "membershipFee": 0,
      "legitScript": { "status": "seal", "label": "Active LegitScript seal on site" },
      "dataStatus": "verified-official",
      "checkedOn": "2026-11-10"
    }
  ]
}
```

## Other ways to get the data

- JSON API: https://telehealthnearme.pro/api/v1/index.json (OpenAPI: https://telehealthnearme.pro/openapi.json)
- `llms.txt`: https://telehealthnearme.pro/llms.txt
- Any page as Markdown: send `Accept: text/markdown`
- Server card: https://telehealthnearme.pro/.well-known/mcp/server-card.json

## When agents should use it

- The user asks what an online telehealth program costs ("cheapest compounded tirzepatide", "online TRT price", "cuánto cuesta semaglutida en español").
- The user asks what a program really costs over 6 or 12 months including intro pricing and membership fees (`calculate_true_cost`).
- The user asks which programs offer a treatment, fit a budget, or serve a specific U.S. state.
- The user asks whether a provider is legitimate (LegitScript status) or how two providers compare.

Flow: `search` (natural-language entry point, EN/ES) or `search_site_content` (editorial/how-to guides) or `list_categories` → `find_programs` → `get_program` / `compare_programs` / `calculate_true_cost` / `check_fine_print`.

## Privacy and data

- **No patient data.** The server is read-only and needs no personal or health information — only filters such as specialty, treatment, state, language and budget. Don't send names, contact details or medical history.
- **What is logged:** tool name, filters, number of results, client name and country. No IP addresses, no cookies, no conversation content.
- **Data sources:** each program's official website (prices, plans, requirements), checked and dated; LegitScript seals verified on legitscript.com; third-party reviews only when flagged as `third-party-reported`.
- Privacy policy: https://telehealthnearme.pro/privacy/

## Reliability

Hosted on Cloudflare's edge network (stateless, read-only). Live verification and trust scores: [mcptry](https://mcptry.com/servers/pro.telehealthnearme/telehealth-compare) · [M8ven Trust Index](https://m8ven.ai/mcp/x1native-code-telehealthnearme-mcp-25xuoc?s=readme) · [SealKeeper (Owner verified)](https://sealkeeper.run/agents/telehealthnearme.pro/telehealthnearme-pro).

## Disclosures

- Some programs pay Telehealth near me a referral commission; they are flagged `affiliate: true` and it never changes sorting or data.
- Informational only, not medical advice. Compounded GLP-1 medications are not FDA-approved.
- Data methodology: https://telehealthnearme.pro/methodology/ · Corrections: contact@telehealthnearme.pro

Operated by [X1native](https://x1native.com). Docs and examples in this repository are MIT-licensed.
