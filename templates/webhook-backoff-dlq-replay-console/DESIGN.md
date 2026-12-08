---
name: "Webhook Backoff & DLQ Replay Console"
colors:
  institutional_alabaster: "#F8FAFC"
  pure_console_white: "#FFFFFF"
  slate_ink: "#0F172A"
  delivered_emerald: "#059669"
  retry_amber: "#D97706"
  dlq_crimson: "#DC2626"
typography:
  swiss_console_headings_queue_filters_metric_labels: { family: "Inter", weights: [400, 500, 600, 700] }
  http_status_codes_ms_delays_hmac_hex_signatures_json_payloads: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Crisp 12-column Swiss systems console cleanly fitting KPI strip + Backoff SVG + DLQ/HMAC workbench at 1440x900 desktop; clean stacked tabs at 390x844 mobile."
radius: "Sharp 6px cards and 4px HTTP status badges."
---

# Webhook Backoff & DLQ Replay Console — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Institutional Alabaster** `#F8FAFC` — Primary daylight Swiss workspace background
- **Pure Console White** `#FFFFFF` — Backoff chart, HMAC verifier, and DLQ event ledger cards
- **Slate Ink** `#0F172A` — Primary headings, HTTP traces, and sharp Swiss grid borders
- **Delivered Emerald** `#059669` — HTTP 200 delivered events, valid HMAC badge, and replayed success
- **Retry Amber** `#D97706` — In-flight exponential backoff queue and HTTP 429 rate-limit traces
- **DLQ Crimson** `#DC2626` — Exhausted Dead-Letter Queue events, HTTP 502/504 failures, and invalid signatures

## Typography
- **Swiss console headings, queue filters & metric labels** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **HTTP status codes, ms delays, HMAC hex signatures, JSON payloads** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Spacing & shape
- Spacing: Crisp 12-column Swiss systems console cleanly fitting KPI strip + Backoff SVG + DLQ/HMAC workbench at 1440x900 desktop; clean stacked tabs at 390x844 mobile.
- Radius: Sharp 6px cards and 4px HTTP status badges.

## Motion
- Animated batch replay progress sweeping across selected DLQ events transitioning HTTP 502/504 -> 200 OK with live latency ms
- Instant dispersion scatter-bar transition on the Backoff Timeline SVG when toggling No Jitter vs Full Jitter

## Imagery
Pure Swiss technical vector diagrams: Exponential Backoff & Thundering-Herd Jitter Dispersion SVG and Delivery Funnel Telemetry.

## Tone
Daylight Swiss systems reliability — surgical alabaster clarity, crisp emerald/amber/crimson delivery semantics, monospace HTTP traces, and zero dark-neon bloat.

---
— Prompt by VibeFather · https://vibefather.ai/t/webhook-backoff-dlq-replay-console · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
