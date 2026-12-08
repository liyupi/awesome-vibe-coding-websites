# Urban E-Cargo Fleet Pitch Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 Swiss industrial-mobility urban e-cargo fleet pitch deck for [BRAND] ('[FLEET_SPEC]', '[RAISE_BADGE]', '[UNIT_EDGE]'). Features an interactive Diesel Van vs E-Cargo Stop-Density SVG comparator, a roll-on modular cargo pod blueprint, and a live Per-Parcel City Fleet Unit Economics Modeler.

- Audience: Urban mobility VCs, European city logistics operators, e-commerce fulfillment directors, and green municipal fleet planners.
- Goal: Prove why weather-protected quad e-cargo bikes paired with 45-second swap stations beat diesel vans on speed, drop cost, and zero-emission city access.
- Tone: Swiss industrial utility precision — clean alabaster clarity, razor-sharp obsidian chassis schematics, energetic Signal Volt Lime highlights, and transparent per-parcel math.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/inter (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Lock desktop 1440x900 viewport cleanly into a strict zero-overflow 16:9 stage supporting Left/Right/Space/Home/End keys, Slide Overview Grid ('G'), Presenter Notes ('N'), and responsive vertical slide stack on 390x844 mobile.

## Variables
- [BRAND] — Urban e-cargo fleet brand (default: "KargoQuad"). Invented zero-emission urban logistics company
- [BRAND_SLUG] — Lowercase domain handle (default: "kargoquad"). Used in fleet partner contact email
- [FLEET_SPEC] — Core vehicle & swap telemetry (default: "280 kg Euro-Pod · 45s Battery Swap · Bike-Lane Legal"). Cover hardware telemetry
- [RAISE_BADGE] — Capital raise header badge (default: "Series A Urban Fleet Brief · €16M"). Header pill without calendar years
- [UNIT_EDGE] — Core parcel cost advantage (default: "€1.38 / Drop vs €2.74 Diesel Van · 24 Stops/Hr"). Key economic headline
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/urban-e-cargo-fleet-pitch-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/urban-e-cargo-fleet-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/urban-e-cargo-fleet-pitch-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
