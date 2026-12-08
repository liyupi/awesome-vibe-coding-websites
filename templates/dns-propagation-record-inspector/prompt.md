# DNS Propagation Record Inspector

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A daylight Swiss DNS resolution tracer and zone-file inspector ([BRAND], sample domain '[DEFAULT_DOMAIN]', authoritative nameserver '[DEFAULT_NS]'). Simulates recursive Root-to-Authoritative lookup waterfalls, live BIND record editing with real-time SPF/DKIM/DMARC/apex linting, and a 12-region global TTL propagation matrix.

- Audience: Site reliability engineers, DevOps teams, cloud architects, and full-stack developers debugging domain migrations and email authentication.
- Goal: Give infrastructure teams an immediate, crystal-clear visual workbench for tracing DNS hops, catching subtle zone-file or SPF/DMARC bugs before production cutover, and copying clean BIND records.
- Tone: Daylight Swiss network-engineering ledger — crisp paper stone canvas, razor-thin 1px borders, emerald propagated badges, amber stale-TTL alerts, and vermilion lint diagnostics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build a deterministic client-side DNS parser, validator, and propagation simulator (`src/lib/dnsEngine.ts`) implementing real SPF lookup-count checking (RFC 7208 10-lookup cap), DMARC tag syntax validation, CNAME-at-apex collision detection, TTL cutover progress simulation across 12 synthetic global edge regions, and clean BIND zone-file + `dig` CLI export.
  - Pre-load rich sample zone records for `[DEFAULT_DOMAIN]` on frame 1 so the recursive trace waterfall, lint panel, and 12-PoP matrix look immediately populated and alive.

## Variables
- [BRAND] — DNS diagnostic console name (default: "ZoneTrace"). Invented developer infrastructure tool brand
- [DEFAULT_DOMAIN] — Default inspected domain (default: "edge.northstarops.io"). Fictional domain pre-loaded on first paint
- [DEFAULT_NS] — Default authoritative nameserver (default: "ns1.northstar-dns.net"). Shown in recursive hop trace
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/dns-propagation-record-inspector in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/dns-propagation-record-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/dns-propagation-record-inspector · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
