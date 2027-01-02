---
name: carouselremix-visual
description: Generate brand-locked 4:5 Instagram carousels, 9:16 TikTok Photo Mode slideshows, and LinkedIn Document PDFs via CarouselRemix Remote MCP v2, render public PNG/PDF URLs headlessly, return client approval portal links, and push drafts upstream of Postiz, PostBridge, or n8n webhooks. Use whenever a user asks to create, repurpose, schedule, render, or publish social carousels or slide decks.
---

# CarouselRemix Visual (`carouselremix-visual`)

Create brand-locked **4:5 (1080×1350) Instagram carousels**, **9:16 (1080×1920) TikTok Photo Mode slideshows**, and **multi-page LinkedIn Document PDFs** through the CarouselRemix Remote MCP v2 server (`https://carouselremix.com/api/mcp`) and Headless Render API (`https://carouselremix.com/api/v1/render`).

CarouselRemix sits **upstream of your scheduler**: it builds on-brand slides, renders public PNG and PDF assets, generates unbranded `/portal/[token]` client approval links, and hands finished drafts directly to **Postiz**, **PostBridge**, or **n8n / Make / Zapier webhooks**.

## When to Load This Skill

Use this skill when the user wants to:
- Turn a topic, blog URL, newsletter issue, YouTube video (with captions), LinkedIn post, X/Twitter thread, podcast transcript, or raw notes into a swipeable 4:5 carousel.
- Lock copy, hex colors, handle, tone, and banned-word guardrails to a specific **Brand Kit** (including multi-client agency workflows).
- Render public `1080×1350` (4:5) or `1080×1920` (9:16) slide PNG URLs and a LinkedIn PDF URL headlessly without opening a browser.
- Share a no-login `/share/[token]` review link or an unbranded `/portal/[token]` client approval portal.
- Push draft or scheduled carousel posts directly to **Postiz** (30+ channels), **PostBridge** (multi-account queues), or a custom HTTPS webhook.
- Schedule saved decks onto the CarouselRemix Weekly Content Calendar.

Do **not** use this skill for video editing timelines or native Instagram Reels audio attachment (see the Instagram native-audio note below).

---

## Setup (60 Seconds)

### 1. Create a Bearer Token

1. Sign in at `https://carouselremix.com/app?tab=extension`.
2. Open **Extension & Agent API** and click **Generate API Token**.
3. Store the `srx_...` secret (shown once) as an environment variable:

```bash
export CAROUSELREMIX_API_TOKEN="srx_YOUR_TOKEN"
```

### 2. Optional: Save Scheduler Destinations Once

Before calling `push_project_to_destination` with `provider: "postiz"` or `"postbridge"`, open `https://carouselremix.com/app?tab=extension` → **Automation & Publishing Pipes** → **Saved Publishing Destinations** and save:
- **Postiz:** Postiz API Key + Default Postiz Integration ID (supports `https://api.postiz.com` or self-hosted HTTPS URLs).
- **PostBridge:** PostBridge API Key + Default PostBridge Account IDs (`https://api.post-bridge.com/v1/posts`).
- **Webhook:** Default public HTTPS webhook URL (optional; you can also pass `webhookUrl` per call).

Credentials are stored encrypted with AES-256-GCM at rest. Agents can inspect masked status (never plaintext keys) via `GET https://carouselremix.com/api/integrations/publish`.

### 3. Connect to Remote MCP v2

- **Endpoint:** `https://carouselremix.com/api/mcp`
- **Transport:** Streamable HTTP (`POST`, JSON-RPC 2.0)
- **Server Info:** `carouselremix-mcp` v`2.0.0` (`protocolVersion: "2025-03-26"`)
- **Headers:**
  - `Content-Type: application/json`
  - `Authorization: Bearer ${CAROUSELREMIX_API_TOKEN}` (optional for public read-only tools)

Example MCP JSON config (OpenClaw, Claude Desktop, Claude Code, Cursor, Windsurf):

```json
{
  "mcpServers": {
    "carouselremix": {
      "url": "https://carouselremix.com/api/mcp",
      "headers": {
        "Authorization": "Bearer ${CAROUSELREMIX_API_TOKEN}"
      }
    }
  }
}
```

### 4. Built-In MCP Resources (Read-Only)

- `carouselremix://llms.txt` (`text/plain`) — concise capability and endpoint overview.
- `carouselremix://catalog.json` (`application/json`) — live catalog of 54 archetypes, 8 repurpose tools, pricing, tier limits, and 18 niches.
- `GET https://carouselremix.com/api/health` — live database, headless renderer, and MCP status probe.
- `GET https://carouselremix.com/api/n8n-templates/{id}?download=1` — zero-login public download for 3 ready-to-import n8n JSON workflows.

---

## Plan Tiers, Credits & Access

| Plan | Price | Credits | Brand Kits | Remote MCP Writes & Render API |
| --- | --- | --- | --- | --- |
| **Free Sandbox** | `$0` | `6 starter credits` (~3 decks) | 1 Brand Kit | Watermarked sandbox testing enabled (`6 calls/hr`) across all 9 MCP tools, `/api/v1/render` & `push-webhook` |
| **Creator** (`solo_monthly` / `solo_annual`) | `$19/mo` (`$190/yr`, `$16/mo` equiv) | `60 cr/mo` (1x rollover up to 120) | 1 Brand Kit | Visual Studio only (watermark-free; `402` on API/MCP writes) |
| **Pro** (`pro_monthly` / `pro_annual`) | `$49/mo` (`$490/yr`, `$41/mo` equiv) | `300 cr/mo` (1x rollover up to 600) | 3 Brand Kits | Production · watermark-free · Postiz/PostBridge/n8n push + HMAC webhooks + VAT invoices |
| **Agency** (`agency_monthly` / `agency_annual`) | `$99/mo` (`$990/yr`, `$83/mo` equiv) | `650 cr/mo` (1x rollover up to 1,300) | 15 Brand Kits | Production · unbranded `/portal/[token]` · 5-brand batch (single-operator workspace) |
| **White-Label Studio** (by inquiry) | `$199/mo` (`$1,990/yr`, `$166/mo` equiv) | `1,400 cr/mo` (1x rollover up to 2,800) | Unlimited | Production · custom-domain `/portal/[token]` · 15-brand batch |

Active paid subscribers can add non-expiring top-up packs (`$29` for `100` credits). Monthly credits always spend before top-up credits. Failed MCP LLM generations automatically refund credits, and outbound webhooks include per-user copyable/rotatable `whsec_...` HMAC-SHA256 `X-CarouselRemix-Signature` (`sha256=...`) headers, automatic 3× retry on transient 5xx failures, and persisted 20-push Delivery Logs inside Studio → Automation.

**Credit costs per action:**
- `generate_carousel_from_topic`: `2` credits
- `repurpose_to_carousel`: `2` credits
- `blueprint_extract` / `motion_export`: `1` credit
- Full AI Visual / Studio photo generate, edit, or cutout: `2` credits per slide/operation
- Discovery tools, reads, scheduling, rendering, and destination pushes: `0` AI generation credits

---

## Autonomous Agent Playbook (All 9 MCP v2 Tools)

Always verify context first (Step 1), create or repurpose with brand locking (Step 2), render assets if not already rendered (Step 3), and then push or schedule (Step 4).

### Step 1 — Discover Formats & Read Account Context

#### 1. `get_public_catalog` (no auth required · read-only)
Returns all 54 visual archetypes, remixable templates, 8 repurpose converters, pricing, server-enforced tier limits, and 18 niche directories.
- **Arguments:** `{}`

#### 2. `list_niche_ideas` (no auth required · read-only)
Searches Instagram carousel hook frameworks and sample decks across 18 small-business and creator niches.
- **Arguments:**
  - `query` (`string`, optional): keyword filter such as `"yoga"`, `"gym"`, `"medspa"`, `"saas"`, or `"cafe"`.

#### 3. `list_brand_kits` (Bearer token · read-only)
Lists the user's Brand Kits (`id`, `name`, `handle`, `niche`, `dmKeyword`, `personaLockedRefs`, `isDefault`). **Call this before generating** whenever a user manages multiple brands or clients so you pass the right `brandKitId`.
- **Arguments:** `{}`

#### 4. `list_projects` (Bearer token · read-only)
Lists saved carousel projects with `id`, `title`, `archetype`, `approvalStatus`, `publishStatus`, `scheduledFor`, `editorUrl`, `shareUrl`, and `updatedAt`.
- **Arguments:**
  - `limit` (`integer`, optional, `1–30`, default `15`)

### Step 2 — Generate or Repurpose Brand-Locked Decks (2 Credits)

#### 5. `generate_carousel_from_topic` (Bearer token + paid plan · 2 credits)
Generates a saved 5–10 slide brand-locked carousel from a topic prompt and archetype.
- **Arguments:**
  - `topic` (`string`, required): core topic or angle (at least 4 characters).
  - `brandKitId` (`string`, optional): target Brand Kit ID (defaults to the user's default kit).
  - `archetype` (`string`, optional, default `"editorial-bold"`): any of the 54 archetype IDs from `get_public_catalog` (common defaults: `editorial-bold`, `split-compare`, `checklist-framework`, `myth-vs-fact`, `product-faq-macro`, `apple-notes`, `composed-blocks`).
  - `slideCount` (`integer`, optional, `5–10`, default `7`): capped server-side by plan tier.
  - `customNote` (`string`, optional): tone, chapter focus, or angle guidance (up to 400 chars).
  - `renderAssets` (`boolean`, optional, default `false`): set `true` to immediately render `slideImageUrls[]`, `pdfUrl`, and `portalUrl` in the same call.
  - `aspectRatio` (`string`, optional, default `"4:5"`): `"4:5"` (`1080×1350`) or `"9:16"` (`1080×1920` native safe-zone canvas when `renderAssets: true`).
- **Returns:** `projectId`, `title`, `slideCount`, `creditsRemaining`, `editorUrl`, `shareUrl`, `caption` (plus `aspectRatio`, `slideImageUrls`, `pdfUrl`, `portalUrl`, `renderProvider` or non-fatal `renderWarning` when `renderAssets: true`).

#### 6. `repurpose_to_carousel` (Bearer token + paid plan · 2 credits)
Converts an existing public source or pasted text into a saved brand-locked carousel.
- **Arguments:**
  - `toolId` (`string`, required): one of `"url"`, `"youtube"`, `"linkedin"`, `"tweet"`, `"text"`, `"newsletter"`, `"podcast"`. (For PDF uploads, use multipart `POST https://carouselremix.com/api/repurpose`.)
  - `sourceUrl` (`string`, optional): public URL for `url`, `youtube`, `tweet`, `linkedin`, or `newsletter`.
  - `rawText` (`string`, optional): pasted post copy, thread, transcript, or notes (preferred for LinkedIn auth-walled URLs, multi-tweet threads, and uncaptioned YouTube videos; minimum 40 chars for `text`/`podcast`/newsletter fallback).
  - `brandKitId` (`string`, optional)
  - `archetype` (`string`, optional): defaults to the converter's best-fit archetype.
  - `slideCount` (`integer`, optional, `5–10`, default `7`)
  - `customNote` (`string`, optional, up to 300 chars)
  - `renderAssets` (`boolean`, optional, default `false`)
  - `aspectRatio` (`string`, optional, default `"4:5"`): `"4:5"` or `"9:16"` when `renderAssets: true`.
- **Returns:** same payload shape as `generate_carousel_from_topic`.

**Source reliability rule:** For LinkedIn posts, prefer `rawText` because LinkedIn frequently blocks automated fetches. For multi-tweet X threads, pass the full thread in `rawText` (public URL fetch uses X's single-tweet oEmbed). For YouTube, ensure captions are enabled or supply the transcript in `rawText`.

### Step 3 — Render Public Slide PNGs & LinkedIn PDFs

#### 7. `render_project_assets` (Bearer token + paid plan · 0 AI credits)
Renders a saved carousel server-side into cached public `1080×1350` PNG `slideImageUrls[]` and/or a multi-page LinkedIn Document `pdfUrl`.
- **Arguments:**
  - `projectId` (`string`, required): saved `CarouselProject` ID.
  - `format` (`string`, optional, default `"both"`): `"png_urls"`, `"pdf"`, or `"both"`.
  - `aspectRatio` (`string`, optional, default `"4:5"`): `"4:5"` (`1080×1350`) or `"9:16"` (`1080×1920` native TikTok/Reels safe-zone canvas).
  - `force` (`boolean`, optional, default `false`): bypass cache and force a fresh render.
- **Returns:** `projectId`, `title`, `slideCount`, `aspectRatio`, `slideImageUrls`, `pdfUrl`, `shareUrl`, `portalUrl`, `caption`, `cached`, `provider`.

#### Direct Headless Render API — `POST https://carouselremix.com/api/v1/render`
Use this REST endpoint when chaining from n8n, shell scripts, or when specifying output aspect ratio (`4:5` for Instagram/LinkedIn, `9:16` native safe-zone canvas for TikTok Photo Mode / Reels):

```bash
curl -sS -X POST https://carouselremix.com/api/v1/render \
  -H "Authorization: Bearer $CAROUSELREMIX_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "projectId": "PROJECT_ID",
    "format": "both",
    "aspectRatio": "9:16",
    "force": false
  }'
```

- `aspectRatio`: `"4:5"` (default, `1080×1350`) or `"9:16"` (`1080×1920`, keeps key text clear of TikTok/Reels top header and bottom caption overlays).
- `format`: `"png_urls"`, `"pdf"`, or `"both"` (default `"both"`).
- `force`: `boolean` (default `false`).
- Note: cache keys separate `4:5` and `9:16` renders so repeated requests never collide.

### Step 4 — Schedule or Push Upstream of Your Scheduler

#### 8. `schedule_project` (Bearer token + paid plan)
Assigns or clears a date on the CarouselRemix Weekly Content Calendar and updates `publishStatus`.
- **Arguments:**
  - `projectId` (`string`, required)
  - `scheduledDate` (`string | null`, optional): `YYYY-MM-DD`, ISO-8601 timestamp, or `null` to unschedule.
  - `publishStatus` (`string`, optional): `"draft"`, `"scheduled"`, or `"published"`.
- **Returns:** `id`, `title`, `scheduledFor`, `publishStatus`, `calendarUrl`.

#### 9. `push_project_to_destination` (Bearer token + paid plan)
Automatically renders slide assets (`"png_urls"` for Postiz/PostBridge, `"both"` for webhooks) and pushes the carousel to your connected destination.
- **Arguments:**
  - `projectId` (`string`, required)
  - `provider` (`string`, required): `"postiz"`, `"postbridge"`, or `"webhook"`.
  - `webhookUrl` (`string`, optional): public HTTPS URL override for `provider: "webhook"`.
  - `postizIntegrationId` (`string`, optional): Postiz channel integration ID override.
  - `postBridgeAccountIds` (`integer[]`, optional): positive integer PostBridge social account IDs override.
  - `scheduleAt` (`string | null`, optional): ISO-8601 timestamp for scheduled publishing.
  - `isDraft` (`boolean`, optional): defaults to `true` unless `scheduleAt` is provided.
  - `aspectRatio` (`string`, optional, default `"4:5"`): `"4:5"` (`1080×1350`) or `"9:16"` (`1080×1920` native TikTok/Reels safe-zone canvas).
- **Returns:** `ok`, `provider`, `projectId`, `title`, `slideCount`, `aspectRatio`, `slideImageUrls`, `pdfUrl`, `shareUrl`, `portalUrl`, `renderWarning`, `delivery` (`statusCode`, `externalId`, `endpointHost`, `responseSnippet`).

When `isDraft` is `false` and `scheduleAt` is set, CarouselRemix also updates the project's `publishStatus` to `"scheduled"` on the internal calendar.

**Default safety rule:** Always push with `isDraft: true` unless the user explicitly gives a publish time and asks to schedule live.

---

## Battle-Tested Agent Recipes

### Recipe A — Autonomous SlideTok / IG + Postiz Loop

Goal: Turn a topic or URL into a finished carousel, render public PNG/PDF URLs, queue a **draft** inside Postiz, and return review links.

1. Call `list_brand_kits` to resolve the target `brandKitId` (or confirm the default kit).
2. Call `generate_carousel_from_topic` (or `repurpose_to_carousel` for a URL/transcript) with:
   ```json
   {
     "topic": "5 pour-over grind mistakes that make home espresso sour",
     "brandKitId": "bk_target_id",
     "archetype": "editorial-bold",
     "slideCount": 7,
     "renderAssets": true
   }
   ```
   - Optional for TikTok Photo Mode 9:16: pass `"aspectRatio": "9:16"` directly to `generate_carousel_from_topic` / `render_project_assets` / `push_project_to_destination`, or call `POST /api/v1/render` with `{ "projectId": "<projectId>", "format": "png_urls", "aspectRatio": "9:16" }`.
3. Call `push_project_to_destination` with:
   ```json
   {
     "projectId": "<projectId>",
     "provider": "postiz",
     "isDraft": true
   }
   ```
   (Swap `"provider"` to `"postbridge"` for PostBridge, or `"webhook"` with `"webhookUrl"` for n8n/Make.)
4. Return to the user:
   - `shareUrl` (no-login slide review + Mobile QR handoff)
   - `portalUrl` (when client portal is enabled on the Brand Kit)
   - `pdfUrl` (ready for LinkedIn Document posts)
   - `delivery.externalId` and `delivery.endpointHost` from the Postiz receipt
   - Post caption and DM CTA keyword

### Recipe B — Multi-Client Agency Weekly Production

Goal: Generate a weekly batch across multiple client Brand Kits, render both PNGs and LinkedIn PDFs, and deliver unbranded approval portal links.

1. Call `list_brand_kits` to collect every active client `brandKitId`, `name`, `handle`, and `dmKeyword`.
2. For each client brief, call `generate_carousel_from_topic` or `repurpose_to_carousel` sequentially (use `brandKitId` on every call so colors, fonts, banned words, and locked persona photos never bleed between clients).
3. For each created `projectId`, call `render_project_assets` with:
   ```json
   {
     "projectId": "<projectId>",
     "format": "both"
   }
   ```
4. Optionally call `schedule_project` to assign each deck's `YYYY-MM-DD` date on the Weekly Content Calendar.
5. Group outputs by client and return one clean digest containing:
   - Client name & handle
   - Unbranded `portalUrl` (`/portal/[token]` on Agency and White-Label Studio plans)
   - `shareUrl` per deck
   - `pdfUrl` (LinkedIn carousel PDF)
   - `slideImageUrls[]` count and caption

---

## Error Handling Guide

MCP tool responses wrap JSON inside `result.content[0].text` with `isError: true` on failures. REST endpoints return standard HTTP status codes.

| Signal | Meaning | Agent Action |
| --- | --- | --- |
| `401` / `"Authentication required"` | Missing, invalid, or revoked Bearer token | Stop and ask the user to generate a new `srx_...` token at `https://carouselremix.com/app?tab=extension` and set `CAROUSELREMIX_API_TOKEN`. |
| `402` / `PLAN_UPGRADE_REQUIRED` | Account is on Creator (`$19/mo`, Visual Studio only) or subscription inactive and called a write, render, or push tool | Explain that Free Sandbox includes watermarked sandbox testing (`6 calls/hr`), while unwatermarked production MCP writes, `/api/v1/render`, and scheduler pushes require Pro (`$49/mo`), Agency (`$99/mo`), or White-Label Studio (`$199/mo`). Link to `https://carouselremix.com/pricing`. |
| `429` / `SANDBOX_RATE_LIMITED` | Free Sandbox exceeded `6 calls/hr` test limit | Wait `Retry-After` seconds or upgrade to Pro (`$49/mo`) / Agency (`$99/mo`) for production throughput. |
| `402` / `INSUFFICIENT_CREDITS` | Not enough credits for generation (2 cr/deck) | Report `available` vs `required` credits and suggest adding a `$29` 100-credit top-up pack inside Studio. |
| `400` missing destination ID | Postiz Integration ID or PostBridge Account IDs not saved or passed | Direct the user to `https://carouselremix.com/app?tab=extension` → Saved Publishing Destinations, or ask for `postizIntegrationId` / `postBridgeAccountIds` to pass per call. |
| `400` blocked URL | SSRF guard rejected localhost, private IP, or non-HTTPS destination URL | Ask for a public `https://` endpoint URL. |
| `404` / `PROJECT_NOT_FOUND` | `projectId` does not exist or belongs to another account | Run `list_projects` to fetch a valid `projectId`. |
| `503` / `RENDER_PROVIDER_NOT_CONFIGURED` | Managed Chromium renderer is not configured on the server | For `webhook`, the push still delivers metadata, `shareUrl`, and `portalUrl` with `renderWarning`. For `postiz` / `postbridge`, PNG URLs are required: return `shareUrl` + `editorUrl` so the user can export in Studio, or note the server needs `CF_ACCOUNT_ID` + `CF_BROWSER_RENDERING_TOKEN` (or `BROWSERLESS_API_KEY`). |

---

## Instagram Native-Audio Best Practice

Instagram's API does not attach trending commercial audio tracks to auto-published photo carousels. When a campaign relies on trending Instagram audio:
1. Render the deck with CarouselRemix (`render_project_assets` or `push_project_to_destination` with `isDraft: true`).
2. Share the `shareUrl` (includes **Mobile QR Handoff**) with the creator or account manager.
3. Have them download the `1080×1350` PNGs to their phone, post natively in the Instagram app, and attach a trending audio track before publishing.

For LinkedIn Document PDFs, TikTok Photo Mode drafts, and silent Instagram carousels, automated Postiz / PostBridge draft queues work end-to-end without manual downloads.

---

## Copy & Quality Check

Before presenting generated captions or custom notes to a user:
- Keep Slide 1 hooks concrete and under 12 words.
- Avoid generic filler words and buzzwords (Brand Kits enforce banned words server-side).
- Never fabricate metrics, testimonials, or performance stats — ground proof slides in the source URL, notes, or user-supplied data.
