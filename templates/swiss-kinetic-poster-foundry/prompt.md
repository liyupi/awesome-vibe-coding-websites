# Swiss Kinetic Poster Foundry

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A contemporary Zurich cultural exhibition hall and dynamic kinetic-typography poster platform for [BRAND] located at [HALL_ADDRESS]. Built on stark gallery white (#FAFAFA), carbon black (#0A0A0A), Klein cobalt (#1D4ED8), and electric vermilion-orange (#FF4F00), the site opens with an oversized kinetic modular poster grid whose bold typographic strips shift and stretch smoothly with pointer velocity and scroll rhythm, continues into a centerpiece Interactive Live Poster-Grid Composer (editable exhibition poster copy, 4 Swiss colorways, 4 modular grid ratios, 3 aspect formats, live velocity reactivity / strip stretch / wave tempo controls, localStorage persistence, and offline high-DPI PNG poster export), presents a filterable Swiss tabular exhibition hall program schedule with one-click loading into the composer, articulates a 3-part Swiss Kinetic Poster design grammar with click-to-copy color swatches, and offers an optional crisp mechanical gallery-metronome Web Audio toggle.

- Audience: Contemporary cultural exhibition halls, graphic design festivals, independent type foundries, editorial art directors, and frontend engineers building expressive kinetic Swiss typography on the web.
- Goal: Deliver a museum-grade Swiss Kinetic Poster design style specimen where stark mathematical grid discipline meets electrifying pointer- and scroll-driven typographic motion—100% original and pure code.
- Tone: Bold, razor-sharp, architectural, and culturally contemporary—grounded in Zurich International Typographic Style clarity, kinetic spatial rhythm, and unpretentious gallery precision with strictly zero calendar years.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false }, and @tailwindcss/vite alongside @vitejs/plugin-react.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700, 800, 900), and @fontsource/ibm-plex-mono (400, 500, 600) directly in src/main.tsx so every font bundles locally into dist/ with zero external CDN requests.
  - Enforce strict 0px Swiss International grid geometry across src/index.css: crisp 1px #0A0A0A and #D4D4D8 structural grid borders, bold kinetic typographic strip transform utilities (`transform-origin` alternating left/center/right for optical scaleX stretch without blurring), tabular-nums for hall schedules and velocity telemetry, and custom stark black/cobalt/vermilion range inputs.
  - Implement src/components/HeroKineticPoster.tsx featuring an oversized 6-strip modular Swiss kinetic poster grid above the fold. Track live pointer velocity (dx/dt smoothed with requestAnimationFrame exponential damping) and window scroll rhythm to smoothly shift opposing typographic strips horizontally and dynamically stretch letter-block scaleX/tracking within safe overflow-hidden Swiss module cells. Display live IBM Plex Mono kinetic telemetry (`VEL px/s · SCROLL PHASE · GRID 12×6`) and 3 instant colorway toggle pills (`Cobalt / Vermilion`, `Klein Monochrome`, `Carbon Inverted`), degrading gracefully to an iconic static Swiss poster layout under prefers-reduced-motion.
  - Implement src/components/PosterGridComposer.tsx combining an interactive live modular kinetic poster canvas/preview with an offline high-DPI HTML5 Canvas 2D exporter (`Export Poster PNG`). Visitors edit 3 poster headline strips + exhibition sub-label, pick 4 Swiss colorways (`Klein Cobalt #1D4ED8`, `Electric Vermilion #FF4F00`, `Cobalt + Vermilion Duotone`, `Carbon Black #0A0A0A`), pick 4 modular grid ratios (`60/40 Asymmetric`, `Equal 12-Col`, `Diagonal Staircase`, `Compressed Monumental`), switch 3 poster aspect formats (`A1 Vertical 5:7`, `Gallery Square 1:1`, `Exhibition Wide 16:10`), adjust Velocity Reactivity, Stretch Amplitude, and Harmonic Wave Tempo (with Play/Pause kinetic pulse), and export a crisp 2x PNG exhibition poster with Swiss corner crop marks and grid notation—all persisted in localStorage.
  - Implement src/lib/metronomeAudio.ts using the Web Audio API to synthesize a crisp, ultra-short Swiss mechanical typesetter / gallery click (high-Q woodblock/metal transient) on colorway changes, exhibition loads, and poster exports—strictly after user gesture and controlled by a visible top-bar Kinetic Audio On/Off switch.
  - Centralize exhibition hall program entries (6 recurring gallery programs with room numbers, discipline tags, curatorial notes, and custom poster presets—strictly zero calendar years or dates), Swiss kinetic grammar essays, and palette tokens in src/content.ts.

## Variables
- [BRAND] — Fictional Zurich exhibition hall or kinetic poster foundry name (default: "Rasterwerk Exhibition Hall"). Fictional cultural hall, graphic design museum, or kinetic poster foundry name.
- [TAGLINE] — Hero curatorial exhibition statement (default: "Modular kinetic typography, velocity-responsive exhibition posters, and spatial graphic systems curated in Zurich."). Concise one-sentence Swiss curatorial statement.
- [HALL_ADDRESS] — Fictional exhibition hall street and city address (default: "Limmatquai 88 · Pavilion West · Zurich"). Invented Zurich or European cultural venue address.
- [PRIMARY_CTA] — Primary header and hero button label (default: "Launch Poster Composer"). Smoothly scrolls to the interactive live poster-grid composer.
- [CONTACT_EMAIL] — Fictional exhibition hall curatorial email (default: "curatorial@rasterwerk-hall.example"). Use a fictional .example domain.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/swiss-kinetic-poster-foundry in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/swiss-kinetic-poster-foundry?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/swiss-kinetic-poster-foundry · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
