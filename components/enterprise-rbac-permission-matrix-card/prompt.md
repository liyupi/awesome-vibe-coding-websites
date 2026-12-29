# Enterprise RBAC Permission Matrix Card

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A museum-grade standalone B2B SaaS Role-Based Access Control (RBAC) permission matrix card for [BRAND], centered on a zero-chrome uniform warm-parchment studio stage. Opens directly in its highest-recognition active state with expanded permission groups, cascading role master switches (on, indeterminate, off), tactile spring toggle pills, subtle diff markers on modified cells, and a live unsaved-changes action bar with Reset and Save confirmation transitions. Includes a minimal bottom-right floating corner pill tagged with data-vf-stage-chrome for Web Audio toggle, studio theme preview, and a copyable React/Tailwind TSX code drawer.

- Audience: Frontend engineers, design systems teams, and B2B SaaS product builders integrating enterprise role and permission controls into workspace settings.
- Goal: Deliver a drop-in, realistic-proportion RBAC matrix component that demonstrates physical spring tactile craft, cascading state accuracy, zero-overflow mobile ergonomics, and copy-ready React TSX.
- Tone: Warm, authoritative, tactile, and meticulously crafted — humanist editorial clarity paired with enterprise security precision.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), framer-motion (MIT), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build.sourcemap: false so the static bundle runs cleanly from any relative subpath.
  - Import self-hosted Fontsource weights in src/main.tsx: @fontsource/fraunces/500.css, @fontsource/fraunces/600.css, @fontsource/plus-jakarta-sans/400.css, @fontsource/plus-jakarta-sans/500.css, @fontsource/plus-jakarta-sans/600.css, @fontsource/plus-jakarta-sans/700.css, @fontsource/jetbrains-mono/400.css, and @fontsource/jetbrains-mono/500.css.
  - Configure tailwind.config.js fontFamily tokens: serif -> ['Fraunces', 'Georgia', 'serif'], sans -> ['Plus Jakarta Sans', 'system-ui', 'sans-serif'], mono -> ['JetBrains Mono', 'monospace'].
  - Centralize all brand copy, role definitions, permission groups, initial baseline states, pre-staged diff overrides, and policy presets inside src/content.ts.
  - Create a lightweight src/sound.ts utility using Web Audio API oscillators (zero external audio files) that synthesizes subtle mechanical toggle ticks, group cascade chimes, and save confirmations, disabled by default until user interaction enables sound.
  - Respect prefers-reduced-motion via Framer Motion MotionConfig reducedMotion='user' and CSS media queries.

## Variables
- [BRAND] — Workspace or product name (default: "Alderfield Ops"). Fictional workspace shown in the card scope pill and copyable TSX defaults.
- [WORKSPACE_SCOPE] — Permission policy title (default: "Workspace Access Matrix"). Primary heading inside the standalone RBAC card.
- [POLICY_PRESET] — Default preset label (default: "Balanced Studio"). Active role preset chip highlighted in the card header.
- [SECURITY_NOTE] — Footer audit note (default: "Policy updates propagate to active tokens within seconds."). Short operational reassurance displayed when no unsaved edits remain.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/enterprise-rbac-permission-matrix-card in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/enterprise-rbac-permission-matrix-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/enterprise-rbac-permission-matrix-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
