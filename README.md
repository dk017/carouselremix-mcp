# CarouselRemix MCP Server

[![Remote MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-FF4D2D)](https://carouselremix.com/api/mcp)
[![OpenAPI 3.1](https://img.shields.io/badge/OpenAPI-3.1.0-141413)](https://carouselremix.com/api/openapi.json)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

Official Remote **Model Context Protocol (MCP)** server for [**CarouselRemix**](https://carouselremix.com) — generate brand-locked **4:5 (`1080×1350`) Instagram carousels** and **LinkedIn Document PDFs** directly from **Claude Desktop, Claude Code, Cursor, VS Code, Windsurf, and custom AI agents**.

- **Remote MCP Endpoint:** `https://carouselremix.com/api/mcp`
- **Transport:** Streamable HTTP (`JSON-RPC 2.0`)
- **Public Discovery:** Zero authentication required for read/discovery tools (`get_public_catalog`, `list_niche_ideas`).
- **Authenticated Generation:** Scoped Studio Bearer Token (`srx_...`) for creating Brand-Kit-locked carousels, repurposing PDFs/URLs/YouTube/notes, and scheduling decks.

---

## Why Use CarouselRemix via MCP?

Most AI carousel generators output rigid LinkedIn text cards full of robotic buzzwords. CarouselRemix gives your AI agent:

- **51 Instagram-native 4:5 (`1080×1350`) visual architectures** — Illustrated 3×3 Cheat Sheets, Universal Editable Blocks (timelines, comparison cards, sparklines), Text-Behind-Subject Depth Covers, Apple Notes, iMessage threads, Before/After photo splits, and Offer Flyers.
- **Anti-AI-slop Brand Kit guardrails** — Locks brand hex palette, fonts, `@handle`, DM keyword, and per-brand banned-word lists.
- **8 source-to-carousel repurpose pipelines** — PDF, webpage URL, YouTube video, Substack newsletter, LinkedIn post, Tweet/X thread, podcast transcript, and raw notes.
- **Multi-platform outputs** — 1080×1350 Instagram PNG ZIP, 1-click LinkedIn Document PDF, TikTok 9:16 Photo Mode ZIP, no-login `/share` client approval links, and 10-second Phone QR Handoff for native Instagram music.
- **No mandatory subscription** — Start with 10 free unwatermarked starter credits (no card), `$19` one-time 100-credit packs, `$24/mo` Creator, `$99/mo` Agency, or `$179` Founding Lifetime.

---

## Quick Setup (Zero Local Install Required)

### 1. Claude Desktop / Claude Code / Cursor / Windsurf

Add the remote MCP server to your MCP config file (for public discovery tools, omit the `Authorization` header; for generating carousels in your account, generate a scoped `srx_...` token inside **CarouselRemix Studio → API & Extension**):

```json
{
  "mcpServers": {
    "carouselremix": {
      "url": "https://carouselremix.com/api/mcp",
      "headers": {
        "Authorization": "Bearer srx_your_studio_token_here"
      }
    }
  }
}
```

### 2. Claude Code CLI (One Command)

```bash
claude mcp add --transport http carouselremix https://carouselremix.com/api/mcp \
  --header "Authorization: Bearer srx_your_studio_token_here"
```

### 3. Test Instantly With `curl` (No Auth Required)

List all available MCP tools right from your terminal:

```bash
curl -s https://carouselremix.com/api/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Query public niche carousel ideas (e.g. fitness, cafes, B2B SaaS, yoga):

```bash
curl -s https://carouselremix.com/api/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "list_niche_ideas",
      "arguments": { "query": "saas" }
    }
  }'
```

---

## Available MCP Tools (7 Live Tools)

| Tool Name | Auth | Description |
|---|---|---|
| `get_public_catalog` | Public | Browse all 51 Instagram-native 4:5 visual archetypes, 8 repurpose tools, pricing, tier limits, and 18 niche directories |
| `list_niche_ideas` | Public | Search 108 live swipeable carousel blueprints & hook frameworks across 18 industries |
| `list_brand_kits` | Bearer | Fetch your saved Brand Kits (colors, fonts, `@handle`, tone, banned words, locked persona references) |
| `list_projects` | Bearer | List your saved carousel decks with approval status, direct Editor URL, no-login `/share` review link, and schedule |
| `generate_carousel_from_topic` | Bearer | Generate a complete brand-locked 4:5 carousel deck from a topic prompt and visual archetype (2 credits) |
| `repurpose_to_carousel` | Bearer | Convert a public webpage URL, YouTube link, LinkedIn post, X thread, newsletter, or pasted notes into a brand-locked 4:5 carousel (2 credits) |
| `schedule_project` | Bearer | Assign or unassign a saved carousel project on your Weekly Content Calendar and update `publishStatus` |

---

## Example Prompts to Run in Claude or Cursor

- *"Use CarouselRemix MCP to list the best Instagram carousel formats for a comparison breakdown, then turn my pasted launch notes into a 6-slide carousel using my default Brand Kit."*
- *"Search CarouselRemix niche ideas for fitness coaches and repurpose this Substack URL into a 7-slide 4:5 carousel with a Comment-to-DM closer."*
- *"Show me my latest CarouselRemix projects and return the no-login client review link for the top deck."*

---

## Machine-Readable Discovery & Free Browser Tools

- **MCP Documentation:** https://carouselremix.com/docs/connect-mcp-to-claude-and-chatgpt
- **OpenAPI 3.1 Spec (ChatGPT Actions / SDKs):** https://carouselremix.com/api/openapi.json
- **A2A Agent Card:** https://carouselremix.com/.well-known/agent.json
- **LLMs Index:** https://carouselremix.com/llms.txt & https://carouselremix.com/llms-full.txt
- **Free Zero-Login Browser Tools:**
  - [Instagram 4:5 Safe-Zone & 3:4 Profile Grid Checker](https://carouselremix.com/tools/instagram-safe-zone-checker)
  - [PNG to LinkedIn Carousel PDF Maker (Zero Watermark)](https://carouselremix.com/tools/png-to-linkedin-carousel-pdf)
  - [Instagram Carousel Hook Grader & AI-Slop Checker](https://carouselremix.com/tools/instagram-hook-grader)
  - [Instagram Caption & `...more` Fold Previewer](https://carouselremix.com/tools/instagram-caption-previewer)
  - [Pinterest Pin to Instagram Carousel Converter](https://carouselremix.com/tools/pinterest-to-instagram-carousel)

---

## License

MIT — see [LICENSE](./LICENSE).
