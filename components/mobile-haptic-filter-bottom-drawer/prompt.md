# Mobile Haptic Filter Bottom Drawer

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome standalone UI component stage presenting the [BRAND] Mobile Haptic Filter Bottom Drawer centered on a soft frosted daylight canvas (#F5F6F8). Inside a crisp neutral frosted-white mobile bottom drawer sit an elastic drag-handle pill, [DRAWER_TITLE] header with active filter count badge, a 24-bar live price distribution histogram paired with a dual-thumb range slider ([CURRENCY_SYMBOL]), selectable category, rating, and delivery chips with vivid brand-emerald (#10B981) active states and group counters, a sliding Sort By segmented control, a Clear All reset action, and a live recalculating 'Show N results' primary CTA backed by a local fictional catalog of [CATALOG_LABEL] items with subtle Web Audio haptic ticks. All scenario presets, accent swatches, audio controls, copyable TSX code, and optional credit live strictly inside a compact bottom-right floating Controls & Code pill tagged with data-vf-stage-chrome.

- Audience: Mobile e-commerce engineers, marketplace product designers, and frontend developers building high-craft multi-facet filter drawers and tactile sliders.
- Goal: Deliver a museum-grade, immediately interactive daylight mobile filter drawer primitive with real-time histogram range filtering, crisp active chip counters, spring segmented sorting, live result count updates, and copyable React + Tailwind TSX code.
- Tone: Calm daylight precision, tactile neutral surfaces, vivid emerald focus clarity, and effortless thumb-zone ergonomics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static output runs cleanly from any relative subpath with zero source maps.
  - Import @fontsource-variable/plus-jakarta-sans and @fontsource/jetbrains-mono directly in src/main.tsx; configure Tailwind fontFamily sans and mono with font-variant-numeric: tabular-nums on all price readouts, histogram ranges, active filter counts, and the Show N results CTA.
  - Store [BRAND], [DRAWER_TITLE], [CATALOG_LABEL], [CURRENCY_SYMBOL], [ACCENT_HEX], filter facets (6 categories, 4 rating thresholds, 4 delivery tags, 4 sort options), a deterministic 160-item fictional product catalog generator, filter scenario presets, accent swatches, and the dynamic TSX code generator in src/content.ts.
  - Implement a procedural Web Audio haptic synthesizer in src/lib/audio.ts (lazy AudioContext unlocked strictly on first pointer or keyboard gesture) generating crisp 14ms damped mechanical ticks as dual slider thumbs cross price steps, soft tactile clicks on chip and segmented sort selection, a light swoosh sweep on Clear All, and a clean two-note confirmation chime on Show N results.
  - Set document <title> to '[BRAND] — Mobile Haptic Filter Bottom Drawer' and include an inline geometric frosted-emerald slider-handle SVG favicon in index.html.

## Variables
- [BRAND] — Storefront or marketplace brand name (default: "Linden"). Fictional design-goods storefront name used in the page title, accessible aria labels, and generated TSX code.
- [DRAWER_TITLE] — Filter drawer heading (default: "Filter & Sort"). Concise 2-3 word title shown in the mobile drawer header beside the active filter badge.
- [CATALOG_LABEL] — Catalog domain label (default: "Home Objects"). Short domain subtitle describing the fictional product collection being filtered.
- [CURRENCY_SYMBOL] — Price range currency symbol (default: "$"). Single currency prefix shown on dual-thumb min/max price readouts and presets.
- [ACCENT_HEX] — Active pill and CTA accent hex (default: "#10B981"). Vivid brand accent driving active histogram bars, slider fill track, selected chips, and the primary Show N results button.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-haptic-filter-bottom-drawer in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-haptic-filter-bottom-drawer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-haptic-filter-bottom-drawer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
