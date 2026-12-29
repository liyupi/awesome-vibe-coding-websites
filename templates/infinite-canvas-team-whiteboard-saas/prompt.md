# Infinite Canvas Team Whiteboard SaaS

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A flagship calm-workspace SaaS website for [BRAND], a collaborative infinite canvas whiteboard platform featuring a genuinely interactive hero whiteboard (pan, zoom, draggable sticky notes, live SVG bezier connectors, simulated teammate cursors, and localStorage persistence), loadable workshop template gallery, and transparent team seat pricing.

- Audience: Product managers, software architects, design leads, and remote engineering teams who run workshops, roadmaps, and system diagrams together.
- Goal: Let visitors experience tactile multiplayer diagramming directly inside the hero within three seconds of landing, load real templates into the canvas, and estimate team seat pricing.
- Tone: Calm, structured, spacious, tactile architectural clarity — uncluttered modular utility that respects focus.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static assets resolve cleanly from any subdirectory.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700, 800), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx.
  - Centralize brand strings, preset whiteboard graphs (nodes, frames, connectors), template gallery specs, pricing tiers, and FAQ items in src/content.ts keyed off [BRAND], [BRAND_SLUG], [HEADLINE], [PRIMARY_CTA], and [CONTACT_EMAIL].
  - Persist hero whiteboard nodes, connectors, and active preset in localStorage under a namespaced key, with graceful fallback and a Reset Board control.
  - Ensure all pointer interactions on the whiteboard use Pointer Events with setPointerCapture for silky dragging on both desktop mouse and mobile touch without trapping page scroll outside the canvas.

## Variables
- [BRAND] — Workspace brand name (default: "MarrowBoard"). Invented name for the collaborative whiteboard platform.
- [BRAND_SLUG] — Workspace slug (default: "marrowboard"). Lowercase identifier used in sample workspace URLs and keyboard tips.
- [HEADLINE] — Hero headline (default: "Think side by side on an infinite canvas built for calm teams."). Primary hero heading positioned cleanly above the live whiteboard.
- [PRIMARY_CTA] — Primary CTA label (default: "Start a Free Board"). Primary cobalt button label across header and pricing.
- [CONTACT_EMAIL] — Contact email (default: "hello@marrowboard.example"). Contact address in footer and enterprise modal.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/infinite-canvas-team-whiteboard-saas in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/infinite-canvas-team-whiteboard-saas?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/infinite-canvas-team-whiteboard-saas · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
