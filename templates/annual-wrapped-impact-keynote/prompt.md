# Annual Wrapped Impact Keynote

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A vibrant 12-slide 16:9 interactive annual year-in-review keynote for [BRAND] titled [EDITION_LABEL], spotlighting [HEADLINE_METRIC] and the theme '[TAGLINE]' from [HQ_CITY]. Designed in bright Swiss-editorial daylight with bold international cobalt, solar marigold, and signal coral color choreography on warm gallery ivory, it features a live generative chromatic prism Canvas cover, an interactive Q1-Q4 quarterly momentum and milestone explorer, an interactive global dot-matrix telemetry map, a live next-cycle ARR growth scenario planner, subtle opt-in Web Audio chimes, keyboard/swipe/G-grid/N-notes-timer/F-fullscreen controls, and clean 1-slide-per-page landscape PDF print output.

- Audience: Founders, product leaders, marketing teams, board members, and customers celebrating annual milestones and setting next-cycle ambitions.
- Goal: Transform dry annual numbers into an unforgettable, shareable interactive browser keynote that looks like a modern museum exhibition poster and exports cleanly to PDF.
- Tone: Celebratory yet data-grounded, lucid, warm, editorial, and high-craft — crisp numbers paired with human craft.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so all bundled assets load reliably from any subdirectory.
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx — never reference remote font CDNs.
  - Store all 12 slides' copy, quarterly momentum curves, regional telemetry, shipping highlights, customer stories, next-cycle simulator defaults, speaker notes, and variables inside src/content.ts.
  - Build subtle opt-in pentatonic marimba/chime slide feedback purely in src/audio.ts via the Web Audio API (started strictly on user gesture, controlled by a clear sound mute/unmute toggle in the top bar).
  - Include a dedicated @media print stylesheet with @page { size: 16in 9in landscape; margin: 0; }, print-color-adjust: exact, hiding stage chrome/notes so all 12 slides print cleanly one 16:9 slide per page.
  - Ensure every slide fits cleanly inside a 1440x900 desktop 16:9 frame with zero clipping or internal scrollbars, and adapts cleanly to 390x844 mobile vertical layout with zero horizontal overflow.

## Variables
- [BRAND] — Company or studio name (default: "Kestrel Studio"). Invented software or creative company name
- [EDITION_LABEL] — Timeless edition label (default: "Annual Impact · Vol. 04"). Edition header without hardcoded calendar dates
- [HEADLINE_METRIC] — Flagship annual milestone (default: "4.2M Active Teams"). Hero metric featured on cover and summary slides
- [TAGLINE] — Editorial theme line (default: "Craft at velocity, measured in milestones."). Short cover subtitle
- [HQ_CITY] — Headquarters city (default: "Zurich"). City credit shown on cover and closing colophon
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/annual-wrapped-impact-keynote in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/annual-wrapped-impact-keynote?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/annual-wrapped-impact-keynote · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
