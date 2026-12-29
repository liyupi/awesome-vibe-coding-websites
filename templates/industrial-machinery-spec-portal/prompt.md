# Industrial Machinery Spec Portal

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A heavy-duty German-inspired precision CNC machining and industrial hardware showcase portal for [BRAND] located at [PLANT_ADDRESS]. Built on brushed gunmetal steel (#171A1F), cast-iron slate chassis plates (#20252D), anodized milled borders (#424B5A), and industrial safety yellow (#F5B700), the portal features stamped steel-plate bevel framing, subtle SVG hex-bolt corner details, crisp caution diagonal hazard stripe trim bands, tabular metric tolerances (±0.002 mm), a live hero 5-axis trunnion billet preview, a centerpiece Interactive 5-Axis Spindle RPM / Feed-Rate / Alloy-Cutting Simulator with Live HTML5 Canvas Toolpath Preview (5 alloys, live spindle speed, feed rate, axial depth of cut, 3 toolpath modes, through-spindle coolant toggle, real-time chip-load / MRR / thermal telemetry, scrolling G-code monitor, localStorage persistence, and offline PNG engineering sheet export), a 4-module machine architecture & ISO metric tolerance matrix with inline SVG cutaway schematics, a 3-part Industrial Machinery design grammar section with click-to-copy hardware palette swatches, and a Web Audio mechanical relay click audio toggle in the top header.

- Audience: CNC machining center builders, industrial robotics & precision tooling engineers, manufacturing R&D buyers, industrial UI designers, and frontend developers building rugged hardware control interfaces.
- Goal: Deliver a museum-grade Industrial Machinery design style specimen that makes heavy steel craftsmanship, tabular metric precision, and mechanical tactile feedback unmistakable in the browser using 100% pure code.
- Tone: Unflinching, exact, mechanical, and engineering-first—rooted in German DIN machine-plate clarity, verifiable metric tolerances, and rugged workshop honesty with strictly zero calendar years or marketing fluff.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/barlow-condensed (OFL-1.1), @fontsource/ibm-plex-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false }, and @tailwindcss/vite alongside @vitejs/plugin-react.
  - Import @fontsource/barlow-condensed (600, 700, 800), @fontsource/ibm-plex-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600, 700) directly in src/main.tsx so every font bundles locally into dist/ with zero external CDN requests.
  - Craft authentic industrial chassis surface utilities in src/index.css: fine directional brushed-gunmetal linear sheen on #171A1F, stamped steel-plate bevel borders (1px top/left highlight #424B5A + 1px bottom/right recessed dark seam #0B0D10 + crisp inset shadow), crisp 45-degree repeating caution diagonal stripe trim (#F5B700 and #171A1F, used with architectural restraint as narrow 6px–10px hazard bands), tabular-nums utility for all metric readouts, and custom safety-yellow machined range sliders.
  - Implement src/components/ToolpathCanvas.tsx using HTML5 Canvas 2D to render a live 60fps 5-axis CNC machining toolpath simulation: coordinate millimeter grid with vernier edge ticks, chamfered machined billet cross-section shaded dynamically by selected alloy sheen, active safety-yellow (#F5B700) helical/impeller/trochoidal cutter paths, rotating carbide end-mill head with live X/Y/Z/A/C angle indicators, subtle directional chip/coolant mist particles when running, and an offline Export Spec Sheet PNG helper that composites the canvas toolpath and telemetry stamp cleanly without tainting.
  - Implement src/lib/relayAudio.ts using the Web Audio API to synthesize a crisp, tactile mechanical industrial relay clunk (short bandpass-filtered solenoid transient + damped steel contact click) and subtle rotary detent tick when switching alloys, cycling toolpaths, or toggling machine modes—initialized strictly after user gesture and gated by a visible top-bar Relay Audio On/Off switch.
  - Centralize all CNC machine specifications, 5 alloy machinability profiles (specific cutting force Kc, max safe surface speed, thermal conductivity), 3 toolpath presets, 4 mechanical subsystem SVG cutaways, ISO tolerance rows, and copy in src/content.ts, persisting simulator parameters in localStorage.

## Variables
- [BRAND] — Fictional precision CNC machinery manufacturer name (default: "Stahlwerk Precision CNC"). Invented German-inspired or industrial precision machinery manufacturer name.
- [TAGLINE] — Hero engineering mission statement (default: "Five-axis mineral-cast machining centers engineered to hold ±0.002 mm volumetric accuracy across aerospace titanium and hardened tool steels."). One concrete, tolerance-grounded engineering sentence beneath the display headline.
- [PLANT_ADDRESS] — Fictional factory hall and street address (default: "Werkhalle 4 · Industriestrasse 18 · Stuttgart-Nord"). Fictional industrial hall or manufacturing campus address.
- [PRIMARY_CTA] — Primary header and hero button label (default: "Open 5-Axis Simulator"). Smoothly scrolls to the live 5-axis spindle RPM & Canvas toolpath simulator.
- [CONTACT_EMAIL] — Fictional industrial engineering desk email (default: "specs@stahlwerk-cnc.example"). Use a fictional .example domain.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/industrial-machinery-spec-portal in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/industrial-machinery-spec-portal?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/industrial-machinery-spec-portal · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
