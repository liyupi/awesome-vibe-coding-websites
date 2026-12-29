# AI Design-to-Code Workspace SaaS

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A high-conversion precision-dark glass developer SaaS landing page for [BRAND] ('LoomFrame AI' — fictional), an AI visual canvas-to-production-React builder headquartered in [CITY]. An interactive split hero workbench lets visitors toggle live between Wireframe Layout, Polished Glass UI, and Clean TSX/Tailwind Code Output with an instant design-token switcher, framework export tabs, interactive component-tree pipeline inspector, and transparent team plan pricing with a live seat estimator.

- Audience: Frontend engineers, design engineers, product designers, and developer-tool startup founders evaluating visual canvas-to-code workflows.
- Goal: Prove clean code output and zero-drift token fidelity within five seconds via a genuinely interactive hero design-to-code split workbench, backed by framework tabs, engineering telemetry, team pricing calculator, and instant trial modal across 1440x900 desktop and 390x844 mobile.
- Tone: Precision dark-mode instrument engineering, crystalline frosted-glass depth, razor-sharp 1px hairlines, crisp syntax clarity, and restrained technical authority.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure base: './' and build.sourcemap: false in vite.config.ts so relative static asset paths resolve cleanly and zero source maps ship.
  - Import @fontsource/space-grotesk (weights 500, 600, 700), @fontsource/inter (weights 400, 500, 600), and @fontsource/jetbrains-mono (weights 400, 500, 600) locally in src/main.tsx.
  - Centralize all brand variables ([BRAND], [HEADLINE], [TAGLINE], [PRIMARY_CTA], [CITY], [ACCENT_COLOR]), workbench component presets, design-token palettes, framework export templates, bento metrics, pricing tiers, and FAQ items in src/content.ts.
  - Build a deterministic real-time code synthesizer in src/lib/codeGen.ts that renders clean, properly indented, syntax-highlighted React TSX + Tailwind, Vue 3 SFC, Svelte 5, and CSS Design Tokens code directly from the active hero workbench state (selected component preset, accent token, corner radius, spacing density, and surface mode).
  - Synthesize subtle, crisp mechanical UI detents (soft low-volume switch clicks and copy confirmation ping) in src/lib/sound.ts via Web Audio API, muted by default and unlocked strictly after user interaction with a visible mute/unmute toggle in the top header.

## Variables
- [BRAND] — AI design-to-code platform name (default: "LoomFrame AI"). Fictional developer SaaS brand name displayed in the navbar, workbench chrome, and footer.
- [HEADLINE] — Hero primary headline (default: "Design on canvas. Ship clean React instantly."). Concise 6–9 word high-impact developer headline above the interactive split workbench.
- [TAGLINE] — Hero supporting subheadline (default: "Switch between wireframe blueprints, frosted glass UI, and strict TSX + Tailwind code with zero token drift."). One concrete technical sentence explaining the visual canvas-to-code engine.
- [PRIMARY_CTA] — Primary workspace button label (default: "Open Free Canvas"). Main action label used in the top header, hero CTA, and pricing cards.
- [CITY] — Fictional engineering HQ city (default: "San Francisco, CA"). City displayed quietly in the footer metadata.
- [ACCENT_COLOR] — Default optical accent hex (default: "#6366F1"). Primary luminous indigo-violet accent for active workbench states, highlights, and primary CTAs.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/ai-design-to-code-workspace-saas in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/ai-design-to-code-workspace-saas?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/ai-design-to-code-workspace-saas · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
