# Cloud GPU Inference Cluster SaaS

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A flagship commercial AI infrastructure SaaS marketing website for [BRAND], a sub-second serverless GPU inference and autoscaling model cluster platform. Built with precision dark architectural grids, electric volt-lime and high-frequency cyan telemetry visuals, an above-the-fold interactive cluster throughput canvas, a live GPU tier selector and per-second cost/throughput benchmark calculator, a clickable global edge cold-start latency map, a tabbed CLI/SDK quickstart workbench with simulated deployment logs, and a slide-over sandbox provisioning drawer.

- Audience: ML infrastructure leads, AI startup founders, systems engineers, and CTOs evaluating serverless GPU inference latency, throughput economics, and developer ergonomics.
- Goal: Convert technical buyers into sandbox cluster launches by proving sub-second cold starts, transparent per-second economics, and zero-friction CLI deployment through live interactive tools.
- Tone: Technical, surgical, confident, metrics-first, zero marketing fluff; crisp engineering language backed by concrete tabular figures.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so all bundled assets load cleanly from any static subpath with zero source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) directly in src/main.tsx.
  - Configure tailwind.config.js fontFamily tokens: display ('Space Grotesk', sans-serif), sans ('Plus Jakarta Sans', sans-serif), and mono ('JetBrains Mono', monospace), plus custom obsidian surface, volt-lime, and signal-cyan color utilities.
  - Centralize all brand variables, accelerator hardware specs, benchmark pricing formulas, global edge PoPs, CLI/SDK code snippets, engineering case studies, pricing tiers, and FAQs in src/content.ts so swapping any variable updates the entire experience coherently.
  - Add prefers-reduced-motion media query handling in src/index.css and inside Canvas requestAnimationFrame loops so animations gracefully hold crisp static frames when reduced motion is preferred.

## Variables
- [BRAND] — Platform Name (default: "TensorGrid Cloud"). Fictional AI compute infrastructure brand name displayed in the header, hero, CLI docs, and footer.
- [BRAND_SLUG] — CLI & Domain Handle (default: "tensorgrid"). Lowercase handle used for CLI commands, package names, and mock inference endpoints.
- [PRIMARY_TAGLINE] — Hero Display Headline (default: "Sub-Second Serverless GPU Clusters at Global Scale"). Primary hero headline communicating the core infrastructure value proposition.
- [HERO_METRIC] — Headline Latency Proof (default: "180 ms Cold Start"). Compact benchmark pill highlighted in the hero eyebrow and telemetry readout.
- [SUPPORT_EMAIL] — Engineering Contact Email (default: "infra@tensorgrid.example"). Fictional contact address shown in the enterprise provisioning drawer and footer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/cloud-gpu-inference-cluster-saas in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/cloud-gpu-inference-cluster-saas?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/cloud-gpu-inference-cluster-saas · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
