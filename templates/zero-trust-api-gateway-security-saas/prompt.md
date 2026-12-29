# Zero Trust API Gateway Security SaaS

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A flagship high-conversion cybersecurity SaaS landing page for [BRAND], an edge zero-trust API gateway and real-time bot mitigation shield. Features a tactical dark HUD aesthetic with Defense Emerald and Crimson Threat telemetry, an interactive above-the-fold live Threat-Inspection Console where visitors toggle rate-limit, WAF, bot-fingerprint, and JSON schema validation rules to block simulated attack waves on an HTML5 Canvas shield, an interactive 4-layer edge enforcement pipeline, a live Payload Fuzz & Attack Replay Sandbox, a tabbed Policy DSL & CLI workbench, volume-scaled enterprise tiers, and a slide-over deployment drawer.

- Audience: CISOs, application security architects, platform engineering leads, and fintech/SaaS CTOs hardening public and partner APIs against automated abuse and schema exploits.
- Goal: Demonstrate deterministic sub-2ms zero-trust enforcement and developer-friendly policy-as-code directly in the browser to convert technical evaluators into sandbox deployments.
- Tone: Authoritative, tactical, precise, zero-hype; reads like a systems security briefing paired with an interactive defense cockpit.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/chakra-petch (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static assets resolve under any subpath with zero source maps.
  - Import @fontsource/chakra-petch (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/ibm-plex-mono (400, 500, 600) in src/main.tsx.
  - Register display ('Chakra Petch', sans-serif), sans ('Inter', sans-serif), and mono ('IBM Plex Mono', monospace) font families plus tactical obsidian, defense emerald, crimson threat, and amber alert colors in tailwind.config.js.
  - Store all brand variables, threat simulation profiles, 4-layer pipeline metrics, attack replay vectors, policy DSL code templates, volume pricing formulas, engineering proof cards, and FAQ items in src/content.ts.
  - Respect prefers-reduced-motion in CSS and Canvas requestAnimationFrame loops so reduced-motion visitors see crisp static radar/shield readouts without losing interactive verdicts.

## Variables
- [BRAND] — Security Platform Name (default: "AegisEdge"). Fictional zero-trust API gateway brand shown in navigation, HUD telemetry headers, policy docs, and footer.
- [BRAND_SLUG] — CLI & Policy Namespace (default: "aegisedge"). Lowercase identifier used for CLI commands, YAML rule schemas, and simulated edge hostnames.
- [PRIMARY_TAGLINE] — Hero Display Headline (default: "Stop API Abuse Before It Reaches Your Origin"). High-impact security headline anchored above the fold.
- [HERO_METRIC] — Hero Latency Eyebrow (default: "1.4 ms Edge Overhead"). Compact performance telemetry proof displayed in the hero status pill.
- [SUPPORT_EMAIL] — Security Architecture Email (default: "secops@aegisedge.example"). Fictional contact address shown in the enterprise drawer and footer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/zero-trust-api-gateway-security-saas in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/zero-trust-api-gateway-security-saas?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/zero-trust-api-gateway-security-saas · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
