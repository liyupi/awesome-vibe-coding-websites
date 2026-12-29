# Enterprise Annual Product Keynote Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a 12-slide 16:9 interactive enterprise product keynote presentation for [BRAND] unveiling [RELEASE_NAME] in a Stark Monolith Grid aesthetic. Include full keyboard/swipe/click navigation, bottom progress bar + slide counter, G thumbnail overview grid, N speaker notes with a live presentation timer, F fullscreen toggle, crisp 16:9 @media print PDF export, and two genuinely interactive slides (a clickable distributed architecture topology with failover toggle and a live ROI & compute-scale slider model).

- Audience: Technical founders, CTOs, enterprise architects, and B2B product leaders presenting annual platform launches, board updates, or customer keynotes directly from a browser or exported PDF.
- Goal: Deliver an authoritative, low-density executive keynote deck where oversized numbers, architectural diagrams, and live interactive models hold the room without clutter or static slideware limits.
- Tone: Architectural, crisp, confident, and Swiss-editorial — zero marketing fluff, restrained copy density, and decisive engineering telemetry.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/archivo (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so the deck runs cleanly from static object storage with zero source maps.
  - Import self-hosted weights from @fontsource/archivo (600, 700, 800), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx; never load external font CDNs.
  - Configure Tailwind font families: display ('Archivo', sans-serif), sans ('Inter', sans-serif), and mono ('JetBrains Mono', monospace) with tabular-nums enabled on metrics and timers.
  - Centralize all 12 slides' headlines, metrics, speaker notes, architecture nodes, benchmark series, and ROI defaults in src/content.ts so every slide can be customized in one file.
  - Add a dedicated @media print stylesheet in src/index.css declaring @page { size: 16in 9in; margin: 0; }, hiding all presentation chrome/notes/grid overlays, and rendering all 12 slides in exact 16:9 aspect ratio with one slide per printed page (`break-after: page`).
  - Ensure keyboard shortcuts (ArrowLeft, ArrowRight, Space, Home, End, G, N, F, Escape) ignore keystrokes when focus is inside an input/range slider, and ensure swipe handlers yield to range slider drags.

## Variables
- [BRAND] — Enterprise company name (default: "Kova Systems"). Fictional B2B infrastructure or technology brand name.
- [RELEASE_NAME] — Flagship release label (default: "Kova Core v4"). Versioned product or platform release name featured across the keynote.
- [KEYNOTE_TITLE] — Opening cover headline (default: "Infrastructure Without Friction"). Concise 3–5 word cover thesis displayed on Slide 01.
- [SPEAKER_NAME] — Presenter name and role (default: "Maren Lindholm, Chief Architect"). Fictional executive speaker name and title shown on the cover and notes panel.
- [PRIMARY_METRIC] — Hero reliability or scale metric (default: "99.998% Multi-Region Uptime"). Headline proof metric featured on Slide 02.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/enterprise-annual-product-keynote-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/enterprise-annual-product-keynote-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/enterprise-annual-product-keynote-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
