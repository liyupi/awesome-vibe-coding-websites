# Mobile Expandable Ticket Stub Pass

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone, zero-chrome Mobile Perforated Event & Transit Ticket Pass component for [BRAND] centered on a warm alabaster studio canvas (#F7F4EE). Designed with Swiss grid typography and warm cotton-paper surfaces with zero fake phone bezel and zero outer page chrome, the scalloped tear-line ticket card smoothly expands and collapses between a compact seat summary stub and a full scannable vector QR gate pass featuring a Scanner Brightness Boost spotlight toggle, an elastic Save-to-Wallet spring checkmark, and optional gesture-unlocked Web Audio fold/chime ticks—with zero calendar years or dates anywhere.

- Audience: Mobile product designers, ticketing and transit frontend engineers, and design-system teams crafting digital passes, boarding stubs, and tactile mobile wallet cards.
- Goal: Present one singular, museum-grade standalone Swiss warm-paper mobile perforated ticket pass component centered on a pure #F7F4EE alabaster stage, opening directly in its signature expanded QR gate pass state with scalloped tear-line fold mechanics, brightness boost toggle, save-to-wallet spring check, and instant TSX/CSS code export.
- Tone: Warm archival paper, crisp Swiss typographic grid, editorial museum pass craft, tactile and understated.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: motion (MIT), lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource/instrument-serif, @fontsource-variable/inter, and @fontsource-variable/jetbrains-mono directly in src/main.tsx.
  - Centralize all configurable defaults ([BRAND], [EVENT_TITLE], [VENUE_LINE], [HOLDER_NAME], [ACCENT_HEX]), three authentic date-free pass presets (Concert Series default, Rail Express, Gallery Wing — each with gate, section/car, row/zone, seat/berth, admission tier, entry status, and deterministic serial token), Swiss ink palette swatches, and copyable TSX/CSS snippets inside src/content.ts.
  - Isolate procedural Web Audio API sound synthesis (subtle crisp paper-fold tick when expanding/collapsing the perforated stub, gentle warm click on brightness boost, and soft twin-note wallet save chime) inside src/lib/sound.ts, strictly initialized on user gesture and muted by default.
  - Organize modular components cleanly: src/components/TicketStubPass.tsx (archival warm-paper perforated card with true semicircular left/right side cutouts matching the studio stage, Swiss 4-column seat grid, interactive tear-line expand/collapse control, smooth spring-animated lower QR gate pass section, Brightness Boost button, and elastic Add-to-Wallet spring check button), src/components/QrMatrixSvg.tsx (deterministic crisp 25x25 architectural inline SVG QR code matrix with authentic finder patterns, quiet zone, and subtle animated optical security sheen — zero external APIs), and src/components/StageControls.tsx (floating fixed bottom-4 right-4 Controls & Code pill with mandatory data-vf-stage-chrome).

## Variables
- [BRAND] — Fictional venue or transit issuer name (default: "Vespera Hall"). Invented architectural concert hall, cultural venue, or transit operator name in the ticket masthead.
- [EVENT_TITLE] — Program or route title (default: "Acoustic Chamber Series"). Concise 2–4 word cultural program or express transit route title (strictly no calendar dates or years).
- [VENUE_LINE] — Hall and gate location line (default: "North Pavilion · Gate 04"). Short venue wing and entry gate or platform identifier (zero dates or wall-clock times).
- [HOLDER_NAME] — Fictional pass holder name (default: "Clara Lindholm"). Invented passenger or guest name printed on the Swiss seat specification row.
- [ACCENT_HEX] — Primary Swiss ink accent hex (default: "#D9381E"). Swiss vermilion ink highlight for issuer punch mark, active gate badge, and perforated accent bar.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-expandable-ticket-stub-pass in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-expandable-ticket-stub-pass?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-expandable-ticket-stub-pass · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
