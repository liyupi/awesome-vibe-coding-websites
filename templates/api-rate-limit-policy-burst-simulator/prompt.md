# API Rate-Limit Policy & Burst Simulator

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A daylight Swiss backend API rate-limit policy simulator for [BRAND] ('[API_TAG]', starter policy '[DEFAULT_TIER]', starter load '[SCENARIO_NAME]'). Compares Token Bucket, Sliding Window, Fixed Window, and Leaky Bucket side-by-side against live bursts and exports production Nginx/Envoy/Lua configs.

- Audience: Backend architects, API platform leads, SREs, and SaaS founders designing resilient multi-tier API rate limits.
- Goal: Visually expose the subtle flaws of Fixed-Window boundary spikes, verify exact HTTP 429 burst behavior across tiers, and generate bug-free production gateway configurations in seconds.
- Tone: Daylight Swiss systems precision — crisp hairlines, unmistakable 200-vs-429 telemetry, and honest distributed-systems math.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/inter (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Implement genuine deterministic Token Bucket, Sliding Window Counter/Log, Fixed Window Counter, and Leaky Bucket simulation engines running over a 30-second sliding timeline plus manual +50 Request Burst injection and live production Nginx/Envoy/Lua config code generators.

## Variables
- [BRAND] — Rate-limit simulator name (default: "QuotaLab"). Invented API developer tool name
- [API_TAG] — Header gateway policy tag (default: "EDGE GATEWAY · MULTI-TIER QUOTAS"). Technical badge in header
- [DEFAULT_TIER] — Default selected pricing tier badge (default: "Pro Tier · 50 RPS / 100 Burst"). Initial active tier summary
- [SCENARIO_NAME] — Default traffic burst scenario (default: "Window Boundary Spike Attack"). Starter simulated traffic load
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/api-rate-limit-policy-burst-simulator in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/api-rate-limit-policy-burst-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/api-rate-limit-policy-burst-simulator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
