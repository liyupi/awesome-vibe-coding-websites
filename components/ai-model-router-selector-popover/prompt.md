# AI Model Router Selector Popover

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone museum-grade multi-model AI router selector popover rendered on a pure uniform obsidian studio canvas. Opens directly in its signature active state with the anchored model trigger pill above an open floating picker featuring instant search, capability tabs, pinned favorites, tiered model rows with speed/context/cost micro-badges, and an inline reasoning effort switch.

- Audience: AI application engineers, design engineers, product teams building chat interfaces, code editors, and multi-model orchestration tools.
- Goal: Provide an authentic, immediately scannable precision-dark SaaS popover primitive with rich keyboard interactions and live routing telemetry while keeping optional studio controls and copyable TSX code tucked in a minimal corner chrome pill.
- Tone: Refined, optical precision-dark engineering — deep layered slate surfaces with crisp inner 1px specular bevels, electric indigo focus states, and razor-sharp tabular numbers.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static builds resolve relative assets cleanly without source maps.
  - Import @fontsource/plus-jakarta-sans/500.css, 600.css, 700.css, @fontsource/inter/400.css, 500.css, 600.css, and @fontsource/jetbrains-mono/400.css, 500.css, 600.css in src/main.tsx — zero external CDN links.
  - Keep all variables, the catalog of 7 fictional models across 4 invented families, effort multipliers, and the formatted copyable TSX/shadcn source snippet in src/content.ts.
  - Implement full keyboard support: ArrowUp and ArrowDown move the active highlight smoothly across visible pinned and catalog rows, Enter confirms selection, P toggles pin on the focused row, and Cmd/Ctrl+K or / focuses the live search bar.
  - Synthesize subtle soft mechanical detent ticks on option hover/selection and a crisp confirmation snap on effort switching using the Web Audio API strictly after user interaction, controlled via a mute switch in the corner pill.
  - Define CSS variables for default precision-dark studio mode and optional crisp light studio mode on the root stage container, with full prefers-reduced-motion overrides.

## Variables
- [BRAND] — Platform Name (default: "Vektor"). Fictional AI platform or routing engine name displayed subtly in the popover metadata and TSX export.
- [BRAND_SLUG] — Component Slug (default: "vektor"). Lowercase identifier used for exported component identifiers and CSS variable prefixes.
- [WORKSPACE_NAME] — Workspace Context (default: "Synthesizer Core"). Short fictional workspace label displayed inside the routing status strip.
- [DEFAULT_MODEL] — Active Default Model (default: "Kestrel-4.2 Reason"). Fictional flagship model pre-selected on initial load; invent matching sibling models when changing domains.
- [ROUTING_POLICY] — Routing Policy Badge (default: "Auto-Fallback · Low Latency"). Short policy summary displayed when Auto-Route fallback is toggled on.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/ai-model-router-selector-popover in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/ai-model-router-selector-popover?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/ai-model-router-selector-popover · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
