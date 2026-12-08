# Hydrogen Electric Seaplane Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 Bauhaus-aviation hydrogen-electric regional seaplane pitch deck for [BRAND] ('[AIRCRAFT_SPEC]', '[RAISE_BADGE]', '[DOCK_METRIC]'). Features an interactive Archipelago Island-Hopping Route & Range SVG Explorer, an orthographic twin-float propulsion schematic, and a live Per-Seat-Mile Direct Operating Cost Modeler.

- Audience: Climate aviation VCs, regional island commuter airlines, coastal hospitality fleets, and port infrastructure funds.
- Goal: Prove why zero-runway hydrogen-electric seaplanes connect congested island archipelagos 5x faster than ferries at 44% lower operating cost than aging Jet-A turboprops.
- Tone: Bauhaus aeronautical precision — crisp fuselage alabaster, signal safety tangerine accents, cobalt marine charts, and disciplined technical proportions.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/inter (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Lock desktop 1440x900 viewport cleanly into a strict zero-overflow 16:9 stage supporting Left/Right/Space/Home/End keys, Slide Overview Grid ('G'), Presenter Notes ('N'), and clean vertical slide stack on 390x844 mobile.

## Variables
- [BRAND] — Seaplane company name (default: "Skagerrak Aero"). Invented regional zero-emission seaplane brand
- [BRAND_SLUG] — Lowercase domain handle (default: "skagerrakaero"). Used in aviation partner email
- [AIRCRAFT_SPEC] — Seating, range & emissions telemetry (default: "19-Seat Hydro-Electric · 720 km Range · Water Vapor Only"). Cover aircraft spec line
- [RAISE_BADGE] — Investment round badge (default: "Series A Mobility Brief · $38M"). Header badge without years
- [DOCK_METRIC] — Harbor turnaround & cost edge (default: "10-Min Floating Dock Turnaround · 62 dBA Takeoff"). Core operational advantage
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/hydrogen-electric-seaplane-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/hydrogen-electric-seaplane-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/hydrogen-electric-seaplane-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
