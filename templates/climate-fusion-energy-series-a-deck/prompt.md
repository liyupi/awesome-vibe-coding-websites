# Fusion Energy Series A Scientific Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a flagship 12-slide 16:9 institutional Series A scientific and commercial fundraising presentation deck for [BRAND], a compact high-field magnetic fusion energy venture raising [TARGET_RAISE] in its [ROUND_NAME] to deliver 24/7 carbon-free baseload electricity for [TARGET_MARKET]. On desktop (>= 768px), each slide renders cleanly inside a proportionally scaled 16:9 cinema stage with zero vertical page scroll and a sleek minimal presenter bar; on mobile (< 768px), all 12 slides render as a touch-friendly vertical scrolling card stack with scroll-synced bottom navigation. Full keynote controls (Arrow keys, Space, Home, End, G overview grid, N speaker notes drawer with live timer, F fullscreen, and clean one-slide-per-page print-to-PDF) surround genuinely interactive plasma physics cutaways, log-scale Q-gain charts, and a real-time LCOE $/MWh grid-parity calculator.

- Audience: Deep-tech climate venture partners, sovereign energy transition funds, industrial power offtakers, and technical scientific diligence committees evaluating fusion engineering readiness.
- Goal: Demonstrate [BRAND]'s high-field superconducting physics breakthrough, verifiable magnet hardware de-risking, and compelling grid-parity plant economics so investors can inspect reactor diagnostics and stress-test $/MWh LCOE live during the pitch.
- Tone: Scientifically rigorous, luminous, institutional, precision-engineered, and visually dramatic with restrained slide text density and concrete physics and financial proof.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/sora (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so the static bundle runs cleanly from any subpath with zero source maps.
  - Import @fontsource/sora (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/ibm-plex-mono (400, 500, 600) locally in src/main.tsx.
  - Centralize all 12 slides' copy, physics datasets, tokamak hotspot specs, magnet benchmark curves, triple-product milestone points, LCOE model defaults, offtake pipeline tiers, roadmap gates, executive bios, and per-slide speaker notes in a single typed src/content.ts module.
  - Sync active slide index with window.location.hash (#/slide/1 through #/slide/12), defaulting cleanly to Slide 1 when the hash is empty or invalid.
  - On desktop (>= 768px), render a fixed logical 1280x720 16:9 stage scaled smoothly to fit inside the viewport above a slim 52px bottom Presenter HUD with zero vertical scrolling. Keep the slide counter and chapter indicator in one place on screen (inside the bottom Presenter HUD only; show the slide top-right counter/chapter only in @media print and on mobile cards). Keep the optional template credit link solely inside Slide 12's unobtrusive footer, never inside the bottom Presenter HUD.
  - On mobile (< 768px), render all 12 slides as a vertically scrolling card stack (16px horizontal padding, 16px vertical gaps between rounded 12px #090B14 slide cards with 1px #222A42 borders, generous bottom clearance above the fixed 56px bottom nav bar with >= 44px touch targets). Keep every slide's interactive controls active in the stack, sync the active slide indicator via IntersectionObserver while scrolling, and smooth-scroll to the selected slide when Prev, Next, or Overview Grid cards are tapped.
  - Include a dedicated @media print stylesheet in src/index.css with @page { size: 16in 9in; margin: 0; }, print-color-adjust: exact, hidden presenter chrome/modals, and a print-only stack outputting all 12 slides sequentially at 16:9 with break-after: page.
  - Respect prefers-reduced-motion everywhere so animated HTML5 Canvas plasma simulations and slide transitions render immediate crisp static high-detail frames when reduced motion is preferred.

## Variables
- [BRAND] — Company Name (default: "Solara Magnetics"). Fictional compact high-field fusion company name displayed across the deck.
- [ROUND_NAME] — Financing Round (default: "Series A Institutional Financing"). Fundraising round label shown on cover and closing ask slides.
- [TARGET_RAISE] — Target Equity Raise (default: "$110M"). Primary Series A equity raise linked to the closing allocation slide.
- [TARGET_MARKET] — Primary Power Offtake Market (default: "Hyperscale AI & Industrial Grids"). Target baseload electricity demand segment highlighted across the pitch.
- [FOUNDER_NAME] — CEO / Co-Founder (default: "Dr. Adrian Mercer"). Lead executive featured on the leadership slide.
- [CONTACT_EMAIL] — Investor Relations Email (default: "ir@solara-magnetics.example"). Fictional IR email displayed in the Slide 12 Data Room bar.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/fusion-energy-series-a-scientific-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/climate-fusion-energy-series-a-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/climate-fusion-energy-series-a-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
