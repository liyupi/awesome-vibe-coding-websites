# Webhook Payload Live Tester Widget

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone museum-grade interactive webhook payload live tester UI component rendered on a zero-chrome uniform studio stage. Developers pick an event schema, inspect and rotate browser-computed HMAC-SHA256 signing headers, fire simulated live deliveries with an animated latency sparkline, and inspect color-coded 200 OK, 429 rate-limit, and 503 retry responses.

- Audience: Backend engineers, API product designers, developer-experience teams, and SaaS founders embedding interactive webhook sandboxes inside documentation or dashboards.
- Goal: Deliver an immediately recognizable, reusable stark-grid React component that demonstrates live cryptographic webhook inspection and tactile delivery telemetry on load while folding optional studio controls and copyable TSX code into a minimal corner pill.
- Tone: Architectural, surgical, high-contrast developer instrumentation — crisp monochrome hairlines anchored by vivid emerald 200 telemetry and electric amber 429 throttle signals.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static hosting works from any subpath without shipping source maps.
  - Import @fontsource/space-grotesk/500.css, 600.css, 700.css, @fontsource/inter/400.css, 500.css, 600.css, and @fontsource/jetbrains-mono/400.css, 500.css, 600.css inside src/main.tsx — zero external CDN links.
  - Centralize all default variables, fictional webhook event presets, response templates, and the copyable TSX source snippet inside src/content.ts so swapping variables updates the entire component cleanly.
  - Implement deterministic browser HMAC-SHA256 signing via window.crypto.subtle.importKey and sign (with a pure-JS fallback if subtle crypto is unavailable in non-secure contexts) so signatures always render instantaneously without network calls.
  - Synthesize subtle tactile click, dispatch tick, emerald 200 confirmation chime, and muted amber 429 buzz using the Web Audio API strictly after user interaction, guarded by a mute toggle in the corner chrome pill.
  - Define CSS custom properties for dark studio mode (default) and optional light studio mode on the root stage container, plus prefers-reduced-motion overrides that collapse animations to crisp instant transitions.

## Variables
- [BRAND] — Platform Name (default: "Relaygrid"). Fictional developer platform or event gateway brand shown on the widget badge and header prefixes.
- [BRAND_SLUG] — Header & CLI Slug (default: "relaygrid"). Lowercase identifier used in X-[BRAND_SLUG]-Signature headers, cURL examples, and exported TSX symbol names.
- [ENDPOINT_HOST] — Target Endpoint Host (default: "hooks.northstar-api.example"). Fictional target hostname pre-filled in the POST webhook destination URL bar.
- [SIGNING_PREFIX] — Signing Secret Prefix (default: "rg_whsec_"). Prefix displayed for the rotatable webhook signing secret token.
- [PRIMARY_EVENT] — Default Event Type (default: "invoice.settled"). Signature webhook event pre-selected on initial load; rewrite the other 3 event presets to fit the same domain.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/webhook-payload-live-tester-widget in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/webhook-payload-live-tester-widget?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/webhook-payload-live-tester-widget · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
