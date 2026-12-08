---
name: "API Webhook Inspector Replay Console"
colors:
  devtools_void: "#0B0D12"
  console_surface: "#131720"
  panel_hairline: "#242B3A"
  electric_mint: "#10B981"
  retry_amber: "#F59E0B"
  error_rose: "#F43F5E"
  replay_cobalt: "#3B82F6"
  terminal_chalk: "#F1F5F9"
typography:
  console_title_pane_headers: { family: "Space Grotesk", weights: [500, 600, 700] }
  filter_controls_descriptions: { family: "Inter", weights: [400, 500, 600] }
  event_ids_http_status_codes_hmac_hex_digests_json_payloads: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Crisp 2-pane master-detail IDE layout on 1440x900 desktop: 54px top bar + 380px scrollable Left Event Stream + spacious Right Inspector (Payload / Headers / HMAC Verifier / Replay Simulator); clean toggleable Stream-vs-Detail tabs on 390x844 mobile."
radius: "Crisp technical 6px panes, 4px HTTP status badges, and sleek monospace copy chips."
---

# API Webhook Inspector Replay Console — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **DevTools Void** `#0B0D12` — Primary full-bleed workbench canvas
- **Console Surface** `#131720` — Event stream rail, JSON inspector pane, and HMAC panel
- **Panel Hairline** `#242B3A` — Crisp 1px DevTools pane dividers
- **Electric Mint** `#10B981` — 200 OK status badges, HMAC VERIFIED shield, and healthy latency spark
- **Retry Amber** `#F59E0B` — 429 Rate-Limited / Exponential Backoff retry indicators
- **Error Rose** `#F43F5E` — 500 Timeout errors and HMAC SIGNATURE MISMATCH alerts
- **Replay Cobalt** `#3B82F6` — Active selected event indicator, Replay Event CTA, and Fire Test Event button
- **Terminal Chalk** `#F1F5F9` — High-contrast primary event names and JSON keys

## Typography
- **Console title & pane headers** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Filter controls & descriptions** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Event IDs, HTTP status codes, HMAC hex digests & JSON payloads** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Spacing & shape
- Spacing: Crisp 2-pane master-detail IDE layout on 1440x900 desktop: 54px top bar + 380px scrollable Left Event Stream + spacious Right Inspector (Payload / Headers / HMAC Verifier / Replay Simulator); clean toggleable Stream-vs-Detail tabs on 390x844 mobile.
- Radius: Crisp technical 6px panes, 4px HTTP status badges, and sleek monospace copy chips.

## Motion
- Subtle slide-in highlight when firing a new synthetic webhook event or appending a Replay delivery attempt
- Instant live badge transition between 'HMAC VERIFIED' (Mint) and 'SIGNATURE MISMATCH' (Rose) as users edit the secret or JSON payload

## Imagery
Pure DevTools precision UI with compact SVG HTTP delivery latency bar chart in the header strip, color-coded status pills, and syntax-colored JSON tree.

## Tone
Razor-sharp DevTools utility — dark matte obsidian surfaces, crisp monospace logs, unambiguous HTTP status color semantics.

---
— Prompt by VibeFather · https://vibefather.ai/t/api-webhook-inspector-replay-console · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
