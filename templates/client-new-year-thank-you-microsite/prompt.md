# Client New Year Thank You Microsite

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a warm cotton-paper, editorial B2B client New Year appreciation microsite for [BRAND] in [STUDIO_CITY], defaulting to partner [DEFAULT_CLIENT] while supporting instant personalization via URL hash (#client=Partner+Name) and an inline client switcher & customizer bar. Feature a split letterpress hero with a deep-pine keepsake foil card, a filterable Q1-Q4 shared-project milestones gallery illustrated with bespoke editorial SVG architecture/telemetry plates and real impact metrics, heartfelt studio team signature cards with original calligraphic SVG handwritten signatures, and an exclusive [SPRINT_OFFER] voucher with an interactive claim modal, offline scannable QR code, genuine 2x Retina PNG Canvas download, @media print keepsake letter layout, subtle Web Audio tactile feedback with mute toggle, localStorage persistence, and a single-file src/content.ts five-minute agency swap architecture. Never include any hardcoded calendar years or specific dates anywhere.

- Audience: B2B client executives, product leaders, and design/engineering agency founders sending personalized New Year gratitude microsites and priority sprint vouchers to valued partners.
- Goal: Deepen long-term client loyalty with a deeply personal, tactile editorial artifact that celebrates shared Q1-Q4 accomplishments and converts partner goodwill into booked Q1-Q2 priority strategy sprints.
- Tone: Warm letterpress editorial, understated studio craft, sincere human gratitude, calm precision without corporate clichés.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), qrcode (MIT), @types/qrcode (MIT), @fontsource/newsreader (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static hosting works cleanly under any subpath without source maps.
  - Import @fontsource/newsreader (400, 500, 600, 400-italic), @fontsource/inter (400, 500, 600), and @fontsource/ibm-plex-mono (400, 500) directly in src/main.tsx.
  - Centralize every editable studio profile, preset client dossier (3 fictional B2B clients with custom KPIs and notes), Q1-Q4 milestones, team reflections, sprint voucher tracks, and footer details inside a single well-documented src/content.ts module so agencies can swap brands and clients in five minutes.
  - Implement URL hash personalization (#client=Encoded+Name) in src/lib/clientHash.ts that reads on load, updates cleanly on client switch or custom name entry (preserving hash routing cleanly), and provides one-click Copy Personalized Link.
  - Synthesize gentle tactile Web Audio feedback (soft cotton-paper tap on client switch, subtle nib scratch / warm marimba-like harmonic chime on voucher claim) in src/lib/sound.ts using zero external audio files; unlock only on user gesture and wire to an always-visible Mute/Sound toggle in the header.
  - Render genuine offline scannable QR codes using the qrcode npm package and implement a crisp 1600x1000 2x Retina letterpress PNG voucher exporter via offscreen HTML5 Canvas in src/lib/voucherExport.ts (awaiting document.fonts.ready before drawing), plus a dedicated @media print A4 keepsake appreciation letter + voucher stylesheet in src/index.css.

## Variables
- [BRAND] — Design or engineering studio name (default: "Northstar Craft Studio"). Displayed in the compass wordmark, letter masthead, voucher issuer seal, and footer.
- [DEFAULT_CLIENT] — Default featured client company (default: "Meridian Labs"). Initial client greeted on arrival when no #client= hash parameter is provided.
- [STUDIO_CITY] — Studio home city (default: "Portland"). Displayed in the letter dateline banner (without calendar year) and footer.
- [SPRINT_OFFER] — Exclusive New Year client voucher title (default: "Complimentary 2-Day Priority Craft Sprint"). Headline offer printed on the letterpress priority voucher and claim modal.
- [STUDIO_EMAIL] — Studio partner contact email (default: "hello@northstarcraft.example"). Fictional .example partner email shown on the voucher redemption note and footer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/client-new-year-thank-you-microsite in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/client-new-year-thank-you-microsite?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/client-new-year-thank-you-microsite · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
