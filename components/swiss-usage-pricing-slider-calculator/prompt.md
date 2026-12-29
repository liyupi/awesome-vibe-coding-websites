# Swiss Usage Pricing Slider Calculator

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform Swiss alabaster canvas (#F5F4F0) with zero permanent headers, navbars, hero copy, sidebars, or footers. Presents ONE sharp-cornered (0-2px radius) Swiss usage pricing calculator card built with exposed 1px hairline structural dividers (#161614 and #D8D5CC), a bold tabular grotesque price readout, a Monthly/Annual (-20%) crisp switch, a calibrated 8-step magnetic range slider from 10K to 5M [UNIT_LABEL] with signal-vermilion (#E03C28) progress fill and precision Vernier tick marks, a live 3-column unit-cost breakdown strip, and user-gesture mechanical detent Web Audio clicks. Optional canvas finish, currency, mute, and copyable shadcn/Tailwind React TypeScript code drawer fold cleanly into a single collapsed bottom-right floating corner pill wrapped in data-vf-stage-chrome.

- Audience: SaaS product teams, developer-tool founders, and frontend design engineers building high-conversion metered billing widgets in React and Tailwind CSS.
- Goal: Spotlight one museum-grade Swiss International Style usage pricing slider calculator on a pure alabaster studio stage at realistic reusable UI dimensions, opening immediately alive at the 250K volume tier so visitors feel crisp magnetic slider detents, live unit-cost math, and billing-cycle transitions on the very first interaction.
- Tone: Disciplined, Swiss-grid architectural, ultra-legible, tactile, and mechanically exact — inspired by classic Swiss typography and precision Vernier measuring instruments.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false } so static output runs cleanly from any relative directory with zero source maps.
  - Import self-hosted @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx; never add external CDN font links to index.html.
  - Organize cleanly into modular files separating the reusable calculator from demo chrome: src/content.ts, src/lib/pricingModel.ts, src/lib/detentAudio.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/components/SwissPricingCalculator.tsx, src/components/MagneticStepSlider.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - CRITICAL: Pin the outer bottom-right floating corner chrome container (holding Mute toggle, Controls trigger/popover, and Code drawer trigger/slide-over) at fixed bottom-4 right-4 (16px inset) and ALWAYS place the exact HTML attribute data-vf-stage-chrome on that outer fixed wrapper so automated card thumbnails and hover videos hide corner chrome cleanly while keeping it 100% interactive in the live demo.
  - Keep the outer 100dvh studio backdrop strictly pure uniform solid #F5F4F0 (default Swiss Alabaster finish) with zero outer gradients, blobs, borders, or gridlines touching viewport edges.
  - Implement 8 calibrated metered pricing tiers in src/lib/pricingModel.ts: [10K ($29/mo, overage $1.20/1K, Starter), 50K ($69/mo, overage $0.95/1K, Starter), 100K ($119/mo, overage $0.80/1K, Growth), 250K ($239/mo, overage $0.60/1K, Growth — default initial step index 3), 500K ($399/mo, overage $0.50/1K, Scale), 1M ($689/mo, overage $0.42/1K, Scale), 2.5M ($1,390/mo, overage $0.34/1K, Enterprise), 5M ($2,490/mo, overage $0.28/1K, Enterprise)]. Annual billing applies an exact 20% discount (rounded to nearest integer monthly equivalent) and computes exact annual dollar savings and effective unit cost per 1K events live.
  - Build src/components/MagneticStepSlider.tsx with true pointer capture (onPointerDown/Move/Up) plus full accessible role='slider' keyboard support (ArrowLeft/ArrowRight/Home/End). Render a crisp 4px sharp track filled up to the thumb in signal vermilion (#E03C28), a machined 18px x 26px dark Vernier cursor thumb (#161614 with 2px centered #E03C28 index hairline), and 8 calibrated vertical tick marks with clickable step labels underneath (condensing cleanly on 390px mobile without overlapping text).
  - Synthesize subtle gesture-gated mechanical detent clicks in src/lib/detentAudio.ts using pure Web Audio API (zero external audio files): a crisp 9ms high-passed mechanical detent tick (2.4 kHz resonant micro-impulse + 520 Hz damped click, pitch stepping gently upward from tier 0 to tier 7) on each slider notch snap, a firmer 14ms dual-click toggle sound on Monthly/Annual switch, and a clean confirmation double-tick on CTA lock. Respect the Mute toggle inside data-vf-stage-chrome.
  - Ensure src/components/SwissPricingCalculator.tsx and MagneticStepSlider.tsx never import StageCornerChrome, ControlsPopover, or CodeDrawer so the Code drawer's 1-click Copy TSX exports a clean, self-contained shadcn/Tailwind + React TypeScript component with zero external URLs.

## Variables
- [BRAND] — Fictional API Platform Name (default: "Helvetia Pulse"). Short fictional developer-infrastructure brand shown in the page title and exported TSX header.
- [PLAN_CODE] — Swiss Index Stamp (default: "01 / METERED API"). Monospace catalog index stamp in the top-left grid cell of the pricing card.
- [UNIT_LABEL] — Metered Usage Unit Label (default: "API events / mo"). Usage metric label displayed next to the selected slider volume.
- [SLA_NOTE] — Footer SLA Specification (default: "99.99% uptime · Sub-20ms edge ingest"). Concise one-line technical commitment displayed in the bottom hairline footer cell.
- [PRIMARY_CTA] — Action Button Label (default: "Start Metered Plan"). Crisp action label on the Swiss primary CTA button.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/swiss-usage-pricing-slider-calculator in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/swiss-usage-pricing-slider-calculator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/swiss-usage-pricing-slider-calculator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
