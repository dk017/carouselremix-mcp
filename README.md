# CarouselRemix MCP Server v2 (`carouselremix-mcp`)

Official Remote Model Context Protocol (MCP) server, Headless Render API docs, and OpenClaw skill for **[CarouselRemix](https://carouselremix.com)** — generate brand-locked **4:5 Instagram carousels**, **9:16 TikTok Photo Mode slideshows**, and **LinkedIn Document PDFs**, then push drafts directly to **Postiz**, **PostBridge**, or **n8n / Make / Zapier** webhooks.

- **Remote MCP v2 Endpoint:** `https://carouselremix.com/api/mcp` (`Streamable HTTP`, JSON-RPC 2.0)
- **Server Info:** `carouselremix-mcp` `v2.0.0` (`protocolVersion: "2025-03-26"`)
- **Headless Render API:** `POST https://carouselremix.com/api/v1/render` (`4:5` & `9:16`)
- **OpenAPI 3.1 Spec:** `https://carouselremix.com/api/openapi.json`
- **A2A Agent Card:** `https://carouselremix.com/.well-known/agent.json`
- **LLMs Reference:** `https://carouselremix.com/llms-full.txt`
- **Bearer Token Setup:** `https://carouselremix.com/app?tab=extension`

---

## 60-Second Quickstart

### 1. Copy-Paste MCP Config

Works with **OpenClaw**, **Claude Code**, **Claude Desktop**, **Cursor**, **Codex**, and **Windsurf**:

```json
{
  "mcpServers": {
    "carouselremix": {
      "url": "https://carouselremix.com/api/mcp",
      "headers": {
        "Authorization": "Bearer srx_YOUR_TOKEN"
      }
    }
  }
}
```

- **Public discovery tools** (`get_public_catalog`, `list_niche_ideas`) work with **zero authentication**.
- **Account read tools** (`list_brand_kits`, `list_projects`) require your `srx_...` Bearer token from [`/app?tab=extension`](https://carouselremix.com/app?tab=extension).
- **Write, render, and push tools** require an active **Pro ($49/mo)**, **Agency ($99/mo)**, or **White-Label Studio ($199/mo)** plan.

### 2. Client-Specific Commands

**Claude Code:**
```bash
claude mcp add --transport http carouselremix https://carouselremix.com/api/mcp \
  --header "Authorization: Bearer $CAROUSELREMIX_API_TOKEN"
```

**Codex (`~/.codex/config.toml`):**
```toml
[mcp_servers.carouselremix]
url = "https://carouselremix.com/api/mcp"
bearer_token_env_var = "CAROUSELREMIX_API_TOKEN"
```

**OpenClaw / ClawHub Skill (`carouselremix-visual`):**
```bash
clawhub install carouselremix-visual
```
Or copy `docs/openclaw-skill/SKILL.md` into `~/.openclaw/skills/carouselremix-visual/SKILL.md`.

---

## All 9 Remote MCP v2 Tools

| Tool | Auth / Plan | Credits | Purpose |
| --- | --- | --- | --- |
| `get_public_catalog` | None | `0` | Returns 54 archetypes, templates, 8 repurpose converters, pricing, tier limits, and 18 niches. |
| `list_niche_ideas` | None | `0` | Search Instagram carousel hook frameworks across 18 niches. |
| `list_brand_kits` | Bearer | `0` | Lists saved Brand Kits (colors, handle, DM keyword, persona refs). |
| `list_projects` | Bearer | `0` | Lists saved carousels with approval status, share URL, and schedule. |
| `generate_carousel_from_topic` | Bearer + Paid | `2` | Generates a brand-locked 5–10 slide carousel from a topic prompt. |
| `repurpose_to_carousel` | Bearer + Paid | `2` | Converts a URL, YouTube video, LinkedIn post, Tweet, text, newsletter, or podcast transcript into a deck. |
| `schedule_project` | Bearer + Paid | `0` | Assigns or clears a Weekly Content Calendar date and updates `publishStatus`. |
| `render_project_assets` | Bearer + Paid | `0` | Renders public `1080×1350` PNG `slideImageUrls[]` and/or LinkedIn `pdfUrl`. |
| `push_project_to_destination` | Bearer + Paid | `0` | Renders assets and pushes a draft or scheduled post to Postiz, PostBridge, or HTTPS webhook. |

### Exact Parameter Reference

#### `get_public_catalog`
| Parameter | Type | Required | Notes |
| --- | --- | --- | --- |
| _(none)_ | — | — | Takes `{}`. |

#### `list_niche_ideas`
| Parameter | Type | Required | Notes |
| --- | --- | --- | --- |
| `query` | `string` | No | Optional keyword filter (e.g. `"yoga"`, `"gym"`, `"medspa"`, `"saas"`, `"cafe"`). |

#### `list_brand_kits`
| Parameter | Type | Required | Notes |
| --- | --- | --- | --- |
| _(none)_ | — | — | Takes `{}`. Returns `id`, `name`, `handle`, `niche`, `dmKeyword`, `personaLockedRefs`, `isDefault`. |

#### `list_projects`
| Parameter | Type | Required | Notes |
| --- | --- | --- | --- |
| `limit` | `integer` | No | `1`–`30` (default `15`). |

#### `generate_carousel_from_topic`
| Parameter | Type | Required | Notes |
| --- | --- | --- | --- |
| `topic` | `string` | Yes | Core topic or angle (min 4 characters). |
| `brandKitId` | `string` | No | Brand Kit ID (defaults to user's default kit). |
| `archetype` | `string` | No | One of 54 slide archetype IDs (default `"editorial-bold"`). |
| `slideCount` | `integer` | No | `5`–`10` (default `7`, capped by tier). |
| `customNote` | `string` | No | Optional tone or angle direction (max 400 chars). |
| `renderAssets` | `boolean` | No | Default `false`. When `true`, renders `slideImageUrls[]`, `pdfUrl`, and `portalUrl` immediately. |
| `aspectRatio` | `string` | No | `"4:5"` (default, `1080×1350`) or `"9:16"` (`1080×1920` native safe-zone canvas) when `renderAssets: true`. |

#### `repurpose_to_carousel`
| Parameter | Type | Required | Notes |
| --- | --- | --- | --- |
| `toolId` | `string` | Yes | `"url"`, `"youtube"`, `"linkedin"`, `"tweet"`, `"text"`, `"newsletter"`, or `"podcast"` (PDF uploads use multipart `POST /api/repurpose`). |
| `sourceUrl` | `string` | No | Public URL for `url`, `youtube`, `tweet`, `linkedin`, or `newsletter`. |
| `rawText` | `string` | No | Pasted post copy, thread, or transcript (recommended for LinkedIn & multi-tweet threads). |
| `brandKitId` | `string` | No | Brand Kit ID (defaults to user's default kit). |
| `archetype` | `string` | No | One of 54 slide archetype IDs (defaults to converter best-fit). |
| `slideCount` | `integer` | No | `5`–`10` (default `7`, capped by tier). |
| `customNote` | `string` | No | Optional angle or focus note (max 300 chars). |
| `renderAssets` | `boolean` | No | Default `false`. When `true`, renders `slideImageUrls[]`, `pdfUrl`, and `portalUrl` immediately. |
| `aspectRatio` | `string` | No | `"4:5"` (default, `1080×1350`) or `"9:16"` (`1080×1920` native safe-zone canvas) when `renderAssets: true`. |

#### `schedule_project`
| Parameter | Type | Required | Notes |
| --- | --- | --- | --- |
| `projectId` | `string` | Yes | Saved `CarouselProject` ID. |
| `scheduledDate` | `string \| null` | No | `YYYY-MM-DD`, ISO-8601 timestamp, or `null` to unschedule. |
| `publishStatus` | `string` | No | `"draft"`, `"scheduled"`, or `"published"`. |

#### `render_project_assets`
| Parameter | Type | Required | Notes |
| --- | --- | --- | --- |
| `projectId` | `string` | Yes | Saved `CarouselProject` ID. |
| `format` | `string` | No | `"png_urls"`, `"pdf"`, or `"both"` (default `"both"`). |
| `aspectRatio` | `string` | No | `"4:5"` (default, `1080×1350`) or `"9:16"` (`1080×1920` native safe-zone canvas). |
| `force` | `boolean` | No | Default `false`. Bypass cached render and force regeneration. |

#### `push_project_to_destination`
| Parameter | Type | Required | Notes |
| --- | --- | --- | --- |
| `projectId` | `string` | Yes | Saved `CarouselProject` ID. |
| `provider` | `string` | Yes | `"webhook"`, `"postiz"`, or `"postbridge"`. |
| `webhookUrl` | `string` | No | Optional public HTTPS webhook URL override. |
| `postizIntegrationId` | `string` | No | Optional Postiz integration ID override. |
| `postBridgeAccountIds` | `integer[]` | No | Optional positive integer PostBridge social account IDs override. |
| `scheduleAt` | `string \| null` | No | Optional ISO-8601 timestamp for scheduled publishing. |
| `isDraft` | `boolean` | No | Defaults to `true` unless `scheduleAt` is set. |
| `aspectRatio` | `string` | No | `"4:5"` (default, `1080×1350`) or `"9:16"` (`1080×1920` native safe-zone canvas). |

### Built-In MCP Resources

- `carouselremix://llms.txt` (`text/plain`)
- `carouselremix://catalog.json` (`application/json`)

---

## Headless Render API (`POST /api/v1/render`)

Render any saved carousel into cached public PNG URLs and/or a multi-page LinkedIn Document PDF without a browser session:

```bash
curl -sS -X POST https://carouselremix.com/api/v1/render \
  -H "Authorization: Bearer $CAROUSELREMIX_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "projectId": "cm8abc123...",
    "format": "both",
    "aspectRatio": "4:5",
    "force": false
  }'
```

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `projectId` | `string` | _required_ | Saved `CarouselProject` ID. |
| `format` | `"png_urls" \| "pdf" \| "both"` | `"both"` | Choose PNG slide URLs, LinkedIn PDF, or both. |
| `aspectRatio` | `"4:5" \| "9:16"` | `"4:5"` | `4:5` renders `1080×1350` (Instagram / LinkedIn); `9:16` renders `1080×1920` native safe-zone canvas (TikTok Photo Mode / Reels). |
| `force` | `boolean` | `false` | Bypass cached asset hash and force a fresh render. |

Response (`200 OK`):

```json
{
  "projectId": "cm8abc123...",
  "title": "5 Pour-Over Grind Mistakes",
  "slideCount": 7,
  "slideImageUrls": [
    "https://carouselremix.com/api/media/render_01.png",
    "https://carouselremix.com/api/media/render_02.png"
  ],
  "pdfUrl": "https://carouselremix.com/api/media/deck_01.pdf",
  "shareUrl": "https://carouselremix.com/share/x9Yz...",
  "portalUrl": "https://carouselremix.com/portal/client-token",
  "caption": "...",
  "cached": false,
  "provider": "cloudflare"
}
```

Status codes: `400` invalid payload, `401` missing/invalid token, `402` `PLAN_UPGRADE_REQUIRED`, `404` `PROJECT_NOT_FOUND`, `503` `RENDER_PROVIDER_NOT_CONFIGURED`.

---

## Encrypted Postiz, PostBridge & Webhook Push

Store scheduler API keys encrypted with **AES-256-GCM** at rest inside CarouselRemix (`GET` / `PUT https://carouselremix.com/api/integrations/publish` or inside [`/app?tab=extension`](https://carouselremix.com/app?tab=extension)).

- **Postiz:** `https://api.postiz.com/public/v1/posts` (or self-hosted HTTPS `postizBaseUrl`). Requires Postiz API Key + Integration ID.
- **PostBridge:** `https://api.post-bridge.com/v1/posts`. Requires PostBridge API Key + one or more positive integer `postBridgeAccountIds`.
- **Custom HTTPS Webhook (n8n, Make, Zapier):** dispatches `{ event: "carousel.pushed", projectId, title, brandKit, shareUrl, portalUrl, caption, dmCta, slideCount, slideImageUrls, pdfUrl, scheduledFor, timestamp }`.

All outbound destination URLs pass SSRF validation (blocking localhost, private ranges, and metadata IPs) and strip `Authorization` headers across cross-origin redirects.

Direct REST push endpoint:

```bash
curl -sS -X POST "https://carouselremix.com/api/projects/PROJECT_ID/push-webhook" \
  -H "Authorization: Bearer $CAROUSELREMIX_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"provider": "postiz", "isDraft": true}'
```

When `RENDER_PROVIDER_NOT_CONFIGURED` occurs:
- `provider: "webhook"` still delivers metadata, `shareUrl`, and `portalUrl` with a `renderWarning`.
- `provider: "postiz"` / `"postbridge"` return HTTP `503` because scheduler APIs require public slide image URLs.

---

## 3 Ready-to-Import n8n JSON Templates

Located in `docs/n8n-templates/` (built-in `HTTP Request` and `Code` nodes — works on n8n Cloud and Self-Hosted with no custom community node required):

| # | File | Trigger | Output |
| --- | --- | --- | --- |
| 01 | `01-rss-newsletter-to-carousel-portal.json` | Hourly RSS Feed Poll | Slack approval card with cover preview, LinkedIn PDF, `/share`, and `/portal` URL |
| 02 | `02-shopify-product-to-ig-tiktok-postiz.json` | `POST` Webhook (Shopify / JSON) | Rendered PNGs + PDF pushed as draft to Postiz or PostBridge (`isDraft: true`) |
| 03 | `03-weekly-multi-client-agency-factory.json` | Weekly Schedule (Mon 08:00) | Loops client Brand Kits and posts one consolidated Client Portal digest |

Setup instructions: `docs/n8n-templates/README.md`.

---

## Simple Pricing

| Plan | Price | AI Credits | Highlights |
| --- | --- | --- | --- |
| **Free Sandbox** | `$0` | `6 starter credits` | 1 Brand Kit · 54 formats · watermarked exports · read-only discovery & account MCP |
| **Pro** | `$49/mo` (`$490/yr`) | `300 cr/mo` (1x rollover up to 600) | 3 Brand Kits · 1 seat · watermark-free · Headless Render API · Remote MCP writes · Postiz/PostBridge/n8n push |
| **Agency** | `$99/mo` (`$990/yr`) | `650 cr/mo` (1x rollover up to 1,300) | 15 Brand Kits · single-operator · unbranded PIN-protected `/portal/[token]` approval portal · 5-brand batch · full API & MCP writes |

Need 15+ client brands or custom domains? Email `contact@carouselremix.com` about **White-Label Studio (`$199/mo` · `1,400 cr/mo`)**. Active Pro, Agency, and Studio subscribers can add non-expiring `$29` / `100`-credit top-up packs inside Studio.

Full pricing details: [carouselremix.com/pricing](https://carouselremix.com/pricing).

---

## Notes & Troubleshooting

- **Instagram trending audio:** Instagram's API cannot attach commercial trending audio to auto-published photo carousels. Use `isDraft: true` or the deck's `shareUrl` (**Mobile QR Handoff**) when a post needs native trending audio.
- **Directory listings:** Compatible with Glama, PulseMCP, MCP.so, OpenClaw / ClawHub, Claude Code, Cursor, Codex, Windsurf, and n8n via Streamable HTTP JSON-RPC 2.0 at `https://carouselremix.com/api/mcp`.
- **Support:** `contact@carouselremix.com` · [carouselremix.com/docs](https://carouselremix.com/docs)
