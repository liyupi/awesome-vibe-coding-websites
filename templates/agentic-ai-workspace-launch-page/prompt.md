# Agentic AI Workspace Launch Page

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A flagship, ultra-high-craft AI developer workspace launch website for [BRAND] ('[PRODUCT_TAGLINE]', installable via `[CLI_CMD]`, starting at [STARTING_PRICE]/seat). Set in deep space sapphire-obsidian illuminated by electric cobalt volumetric light rays and prismatic mint precision accents, the hero embeds a genuinely interactive live multi-agent workspace simulator where visitors click any of 4 realistic workflows ('Migrate Auth to Passkeys', 'Fix P99 Query Lock', 'Generate E2E Matrix', 'Audit Stripe Webhook') and watch a streaming parallel DAG execution graph, live agent logs, millisecond latency ticker, and syntax-colored code diff run right above the fold. Below the hero, every section stays alive: 6 micro-interactive Bento capability tiles, an interactive workload throughput/latency benchmark visualizer, a live team-seat & billing pricing calculator, and an interactive CLI / early-access drawer.

- Audience: AI startup founders, developer-tool teams, engineering VPs, and technical product marketers launching flagship SaaS platforms.
- Goal: Set a new visual and interactive gold standard for AI SaaS product launch pages—proving capability interactively on frame 1 without a single fake static screenshot or generic purple gradient.
- Tone: Razor-sharp engineering clarity, calm technical authority, tactile velocity, zero hype clichés.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative assets resolve cleanly anywhere.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx.
  - Build a silky, subtle volumetric sapphire-cobalt light-beam and precision coordinate-grid Canvas2D backdrop behind the hero (zero heavy GPU stall, full prefers-reduced-motion support) plus crisp interactive SVG DAG node graphs and benchmark curves.
  - Centralize brand variables ([BRAND], [PRODUCT_TAGLINE], [CLI_CMD], [STARTING_PRICE]), all 4 interactive hero agent workflows (with realistic step DAG nodes, durations, and unified code diffs), 6 bento widget datasets, 3 benchmark workload profiles, pricing tiers, and FAQ items in src/content.ts.
  - Ensure zero console errors, zero external API calls, crisp above-the-fold hero composition at 1440x900, and spotless single-column responsiveness at 390x844.

## Variables
- [BRAND] — AI workspace product name (default: "Helios Grid"). Invented AI engineering platform name
- [PRODUCT_TAGLINE] — Hero product promise (default: "Orchestrate parallel agents at native speed."). Crisp hero headline statement
- [CLI_CMD] — Quick-start CLI command (default: "npx helios-grid init"). One-line copyable command shown in hero and CTA
- [STARTING_PRICE] — Pro seat starting price (default: "$24"). Monthly starting seat price on pricing section
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/agentic-ai-workspace-launch-page in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/agentic-ai-workspace-launch-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/agentic-ai-workspace-launch-page · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
