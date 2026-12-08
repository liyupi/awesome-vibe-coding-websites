# API Webhook Inspector Replay Console

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A dark-mode developer webhook debugger and replay workbench named [BRAND] monitoring `[ENDPOINT_URL]` ([ENV_LABEL]). Features a live filterable delivery stream, genuine client-side Web Crypto API HMAC SHA-256 verification against `[HEADER_SIG]` and `[SECRET_DEFAULT]`, syntax-colored JSON payload and HTTP header inspection, synthetic 'Fire Test Event' emitter, and a deterministic Replay Simulator persisted in localStorage.

- Audience: Backend engineers, API integrators, and developer-experience teams debugging asynchronous webhook deliveries and signature mismatches.
- Goal: Provide immediate hands-on clarity for webhook payloads, HMAC verification math, and retry resilience without spinning up tunnels or backends.
- Tone: Razor-sharp DevTools utility — dark matte obsidian surfaces, crisp monospace logs, unambiguous HTTP status color semantics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html always emits relative ./assets/... paths
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx
  - Implement genuine browser HMAC SHA-256 signing and verification in src/hmac.ts using window.crypto.subtle (with a clean pure-JS SHA-256 fallback if subtle is unavailable in non-secure HTTP contexts so headless QA always works with zero errors!)
  - Pre-populate 10 realistic webhook deliveries across billing/auth/order events in src/content.ts keyed off [BRAND], [ENDPOINT_URL], [HEADER_SIG], [SECRET_DEFAULT], and [ENV_LABEL], persisting fired events and replay attempts in localStorage

## Variables
- [BRAND] — Webhook studio name (default: "HookTrace"). Invented webhook debugger brand
- [ENDPOINT_URL] — Default target webhook URL (default: "https://app.acme-cloud.local/api/hooks"). Simulated local listener URL
- [HEADER_SIG] — HMAC signature header name (default: "X-HookTrace-Signature"). Custom signature header key
- [SECRET_DEFAULT] — Initial signing secret (default: "whsec_ht_8a2d4f9c1b6e3075"). Editable secret in HMAC verifier
- [ENV_LABEL] — Environment pill label (default: "Sandbox Listener · eu-west-1"). Shown in top studio bar
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/api-webhook-inspector-replay-console in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/api-webhook-inspector-replay-console?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/api-webhook-inspector-replay-console · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
