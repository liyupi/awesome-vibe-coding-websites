# Rate Limit Algorithm Sandbox

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A daylight Swiss backend engineering simulator ([BRAND], sample protected route '[ENDPOINT]', baseline quota '[DEFAULT_RPS]') comparing Token Bucket, Leaky Bucket, Fixed Window, and Sliding Window Log simultaneously under interactive traffic profiles with animated SVG buckets, live HTTP 200/429 telemetry, and copyable Redis Lua / TypeScript / Nginx code export.

- Audience: Backend engineers, distributed systems architects, API platform leads, and site reliability engineers designing gateway throttling policies.
- Goal: Make subtle API throttling behaviors — especially burst allowance and Fixed Window boundary double-spikes — unmistakably clear through live interactive simulation and ready-to-paste production snippets.
- Tone: Daylight Swiss architectural telemetry — warm technical stone paper, razor-thin 1px graphite borders, crisp emerald 200 vs vermilion 429 indicators, and high-density tabular monospace metrics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Implement a genuine deterministic client-side simulation engine (`src/lib/rateLimitEngine.ts`) executing all 4 algorithms (Token Bucket, Leaky Bucket Queue, Fixed Window Counter, Sliding Window Log) against identical millisecond-timestamped request streams with adjustable Quota Limit, Burst Capacity, Window Size, and Traffic Pattern presets.
  - Generate dynamic production code exports (Redis Lua script, TypeScript middleware, Nginx limit_req config) reflecting the user's exact slider parameters with one-click Copy confirmation.

## Variables
- [BRAND] — Rate-limit engineering console name (default: "ThrottleLab"). Invented developer infrastructure workbench
- [ENDPOINT] — Simulated protected API endpoint (default: "POST /v1/payments/authorize"). Displayed in live gateway header
- [DEFAULT_RPS] — Initial baseline quota label (default: "8 req/s"). Initial rate limit budget badge
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/rate-limit-algorithm-sandbox in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/rate-limit-algorithm-sandbox?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/rate-limit-algorithm-sandbox · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
