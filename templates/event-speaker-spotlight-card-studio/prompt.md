# Event Speaker Spotlight Card Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
[BRAND] is an offline browser-native conference speaker spotlight and session-schedule card generator styled after Swiss editorial print studios. It pairs a live batch speaker roster, six bespoke card layout archetypes, five tactile ink-and-paper themes, custom illustrated geometric SVG speaker portraits alongside local photo upload and geometric mask framing, four social aspect presets (1:1, 16:9, 4:5, 9:16), a side-by-side contact sheet mode, and real 2x/3x high-DPI PNG plus raw vector SVG export with zero backend.

- Audience: Conference producers, summit marketing leads, developer relations teams, event designers, and meetup organizers who need fast, consistent speaker cards across square, widescreen, portrait, and vertical story channels.
- Goal: Let anyone pick a speaker from a pre-populated conference roster (or add their own), switch layouts, themes, aspect ratios, and geometric portrait frames live, and download crisp 2x PNG, 3x PNG, or standalone SVG artwork offline in one click.
- Tone: Editorial, crisp, Swiss print-shop precision—confident graphic hierarchy, tactile drafting mechanics, zero generic startup fluff or neon clichés.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: react (MIT), react-dom (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/ runs cleanly from any static subdirectory without source maps.
  - Import @fontsource/space-grotesk (weights 500, 600, 700), @fontsource/inter (weights 400, 500, 600, 700), and @fontsource/ibm-plex-mono (weights 400, 500, 600) in src/main.tsx.
  - Configure tailwind.config.js fontFamily tokens: display ('Space Grotesk', sans-serif), sans ('Inter', sans-serif), and mono ('IBM Plex Mono', monospace).
  - Keep all default studio metadata, conference copy, 6 sample speakers, 6 layout definitions, and 5 ink-foil themes centralized in src/content.ts so changing variables rewrites all text cleanly.
  - Implement a unified pure-SVG card renderer component (src/components/SpeakerCardSvg.tsx) that draws the exact vector card inside a fixed pixel viewBox for each aspect ratio (1:1 = 1080x1080, 16:9 = 1280x720, 4:5 = 1080x1350, 9:16 = 1080x1920) so both the live stage preview and the offline SVG/2x/3x PNG export engine produce byte-accurate visual parity.
  - Build src/lib/exportCard.ts to serialize the live card SVG with embedded inline font-family declarations and local data-URI portrait images (never external URLs) for direct .svg download, and rasterize via an offscreen HTMLCanvasElement scaled by 2x or 3x after awaiting document.fonts.ready for guaranteed taint-free crisp PNG downloads.
  - Include a dedicated @media print stylesheet in src/index.css that hides studio toolbars and inspectors and formats either the active card or the full 6-speaker contact sheet cleanly onto printed pages with subtle corner crop marks.

## Variables
- [BRAND] — Studio Brand Name (default: "KartaPress"). Short invented name for the card studio interface
- [EVENT_NAME] — Conference Name (default: "MONOGRID SUMMIT"). Conference title printed on every speaker card
- [EVENT_EDITION] — Edition & Venue Line (default: "AUTUMN EDITION · ZURICH HALL"). Timeless edition and venue line (no calendar year)
- [EVENT_URL] — Event Domain or Handle (default: "monogrid.conf"). Short domain or handle printed in the card colophon
- [PRIMARY_TRACK] — Featured Track Label (default: "SYSTEMS ARCHITECTURE"). Primary conference track badge shown on the default speaker card
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/event-speaker-spotlight-card-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/event-speaker-spotlight-card-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/event-speaker-spotlight-card-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
