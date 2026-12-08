# Webhook Backoff & DLQ Replay Console

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A crisp daylight Swiss webhook delivery, exponential backoff jitter & Dead-Letter Queue (DLQ) replay console ([BRAND], sample endpoint '[ENDPOINT_SAMPLE]', policy '[RETRY_POLICY]', header '[SIGNING_HEADER]'). Simulates backoff schedules and thundering-herd jitter dispersion via interactive SVGs, signs/verifies real HMAC-SHA256 webhook headers via `crypto.subtle`, and runs live selective DLQ batch replays.

- Audience: Backend API engineers, platform infrastructure teams, SREs, and fintech/SaaS developers building webhook dispatchers and consumers.
- Goal: Give engineers an instant visual playground to tune retry policies safely, verify real HMAC webhook signatures locally, and rehearse Dead-Letter Queue recovery.
- Tone: Daylight Swiss systems reliability — surgical alabaster clarity, crisp emerald/amber/crimson delivery semantics, monospace HTTP traces, and zero dark-neon bloat.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/inter (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Implement genuine browser-local `window.crypto.subtle` HMAC-SHA256 hex digest computation (`src/lib/webhookCrypto.ts`) over `${timestamp}.${rawPayload}` so modifying any byte of the JSON payload, signing secret, or timestamp flips Signature Valid -> Signature Mismatch immediately, plus deterministic jitter math comparing No Jitter vs Full Jitter vs Equal Jitter vs Decorrelated Jitter.
  - Display all event timestamps relatively (`18s ago`, `4m ago`, `T+00:02:15`, `Attempt 4/7`) with zero hardcoded calendar years, and persist DLQ replay state in localStorage.

## Variables
- [BRAND] — Webhook console app name (default: "HookRelay"). Invented Swiss DevOps platform
- [BRAND_SLUG] — Lowercase domain handle (default: "hookrelay"). Used in exported policy JSON filename
- [ENDPOINT_SAMPLE] — Sample subscriber webhook URL (default: "https://hooks.meridian-billing.dev/v2/events"). Shown in delivery inspector
- [RETRY_POLICY] — Active backoff strategy badge (default: "Base 5s · 2x Exp · Full Jitter · 6 Retries"). Header policy tag
- [SIGNING_HEADER] — Webhook HMAC header format (default: "X-HookRelay-Signature: t=<unix>,v1=<hex>"). Displayed in Web Crypto tester
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/webhook-backoff-dlq-replay-console in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/webhook-backoff-dlq-replay-console?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/webhook-backoff-dlq-replay-console · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
