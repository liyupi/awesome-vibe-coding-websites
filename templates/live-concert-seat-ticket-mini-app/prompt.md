# Live Concert Seat Ticket Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An interactive mobile-first live concert arena seat picker, stage sightline simulator, timed checkout drawer, and dynamic holographic e-ticket wallet mini-app for [BRAND], featuring [SHOW_TITLE] by [ARTIST_NAME] at [VENUE_NAME]. Runs edge-to-edge on mobile phones and inside a sleek framed studio showcase stage with live scenario controls on desktop.

- Audience: Live music fans booking arena seats on mobile devices, and product designers or developers prototyping high-craft ticketing mini-programs.
- Goal: Let visitors inspect arena tiers, zoom and pick seats, verify their exact view of the stage, lock and check out passes under a live timer, display a rotating holographic QR gate pass, and transfer a ticket to a friend — all locally in the browser with zero external requests.
- Tone: Precision concert-tech, atmospheric, crisp, high-contrast nocturnal energy; short scannable labels, tabular figures, zero filler or hype.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so static hosting works from any subpath.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) inside src/main.tsx.
  - Centralize all copy, venue metadata, tier pricing, seat map configuration, pre-minted passes, and fictional transfer contacts in src/content.ts so changing the variables updates every screen consistently.
  - Keep a clean mock persistence adapter in src/lib/storage.ts backed by localStorage for selected seats, active hold timer, minted passes, transferred pass states, and acoustic haptics mute state.
  - Synthesize subtle mechanical click, seat-lock pop, and ticket-mint chime sounds via src/lib/sound.ts using the Web Audio API only after the first user gesture, defaulting to muted with an accessible mute/unmute toggle.
  - Configure custom CSS animations and @media (prefers-reduced-motion: reduce) overrides in src/index.css so all shimmers, spotlight sweeps, and sheet transitions degrade cleanly to crisp static states.

## Variables
- [BRAND] — Ticketing mini-app brand (default: "EchoHall Live"). Fictional live venue or ticketing mini-app name
- [SHOW_TITLE] — Featured concert title (default: "Solstice Pulse: Neon Symphony"). Name of the live performance or concert tour stop
- [ARTIST_NAME] — Headlining artist or ensemble (default: "Kaelen Vance & The Glass Orchestra"). Fictional headlining artist or ensemble name
- [VENUE_NAME] — Venue and district (default: "Meridian Dome Arena, Harbor District"). Fictional venue name and neighborhood
- [CURRENCY] — Ticket currency code (default: "USD"). Three-letter currency code such as USD, EUR, or GBP
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/live-concert-seat-ticket-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/live-concert-seat-ticket-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/live-concert-seat-ticket-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
