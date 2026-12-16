# 3D Electric Bike Frame Configurator

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an ultra-crisp, Braun/Dieter-Rams-inspired Three.js 3D Custom Electric Bike Configurator for [BRAND] showcasing '[BIKE_MODEL]' ('[SPEC_TAG]', [CURRENCY]). Framed in warm architectural studio light-grey (`#F2F1EE`), matte aluminum panels (`#E6E5E0`), industrial graphite (`#15171A`), signal vermilion (`#D94524`), and battery-charge emerald (`#15803D`), it stages a sleek procedural 3D electric bicycle on a soft-shadow studio cyclorama plinth with damped turntable orbit and subtle optional wheel/crank drive animation. Features: (1) 3 Distinct Parametric 3D Frame Architectures (`Urban Step-Through`, `All-Road Gravel Diamond`, `Compact Utility Cargo` with extended rear rack & heavy-duty tires) + Frame Sizing (`S / M / L / XL` subtly adjusting geometry stack/reach and rider fit indicator); (2) Complete Mechanical & Accessory Customization — 6 tactile PBR frame finishes (British Racing Moss, Raw Brushed Alloy, Signal Clay, Obsidian Carbon, Warm Titanium, Matte Chalk), Saddle & Grips (`Tan Saddle Leather`, `Charcoal Alcantara`, `Terracotta`), Drivetrain (`Carbon Belt + Mid-Drive 85Nm` vs `Hub-Drive 55Nm`), Battery Pack (`480Wh Integrated` vs `720Wh Long-Range` + optional `250Wh Range Extender Bottle`), Tires (`Urban Slick`, `Gravel Tanwall`, `All-Terrain Wide`), and Modular Hardware toggles (`Front Porteur Rack`, `Rear Pannier Rack`, `Full Matte Fenders`, `Integrated Halo LED Lighting`); (3) **Studio Day vs Urban Dusk Lighting Toggle** (switching into dramatic twilight studio mode where the integrated flush LED Headlight Beam and Ruby Taillight Bar illuminate convincingly!) + **Component Callout Hotspots** toggle pointing out motor, battery, belt drive, and hydraulic disc rotors; (4) **Real Physics-Based Range, Hill-Climb Torque & Rider Fit Simulator** — real rolling-resistance + aerodynamic-drag + gravitational-grade power physics computing Exact Assisted Range (`km / mi`), Max Climbable Gradient (`%`), Total Bike Weight (`kg`), Motor Torque (`Nm`), and 0–25 km/h Sprint Time across interactive Rider Height/Weight, Assist Mode (`Eco / Tour / Boost`), and Terrain (`Flat City / Rolling Hills / Steep Alpine`) controls, with an interactive SVG **Range vs Terrain Grade Curve**; and (5) Live Commission Pricing + Offline Exports (2x Studio Spec Poster PNG, Dimensioned Frame Geometry SVG, JSON build save/load, and `@media print` Custom Build Sheet PDF).

- Audience: E-bike DTC brands, industrial product designers, urban mobility startups, and bespoke bicycle buyers.
- Goal: Deliver a flagship industrial-design 3D vehicle configurator combining sculptural product craft with authentic range/torque physics and clear conversion pricing.
- Tone: German/Nordic industrial design studio: restrained matte surfaces, crisp engineering callouts, zero gimmicky gaming neon.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle pure-Latin @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 14+ modular TypeScript files across src/engine/ (bikeModel.ts, cyclingPhysics.ts genuine aerodynamic + rolling + gravity climb power physics computing exact Wh/km, range km/mi, max sustainable climb grade %, bike mass kg & rider stack/reach ergonomic fit, materialsPbr.ts procedural brushed alloy, carbon weave, tanwall tire tread & stitched leather CanvasTextures, bikeGeometry.ts sculpting authentic proportioned bicycle frames via smooth TubeGeometry/LatheGeometry/ExtrudeGeometry with fork blades, stem, cockpit grips, sculpted saddle, crankset + belt ring, spoked wheel rims, ventilated brake rotors, racks, fenders & glowing flush LED halo headlight/taillight, scene3d.ts studio cyclorama shadow catcher, Studio Day & Urban Dusk lighting rigs, smooth wheel-spin test toggle & camera presets Hero 3/4, Side Profile, Cockpit Close-Up, Drivetrain), src/presets/ (editions.ts with 4 signature builds), src/store/ (bikeStore.ts with 50-step undo/redo), src/components/ (TopBar.tsx, Viewport3D.tsx, ConfiguratorRail.tsx, RangePhysicsPanel.tsx, GeometrySvgSpec.tsx), and src/exporters/ (exportBike.ts).
  - Ensure bicycle frame proportions (wheelbase, headtube angle ~71°, seat-tube angle ~73°, BB drop, fork rake, saddle & handlebar height) look authentically engineered like a real €4,000 European industrial e-bike!
  - Implement full offline exports: 2x Studio Spec Poster PNG (compositing crisp 3D render with serif/grotesk model stamp, weight kg, range km, torque Nm & price), 2D Frame Geometry SVG, JSON build save/load, and `@media print` Custom Commission PDF.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across all 3 frame architectures, PBR finishes, racks/fenders, Urban Dusk LED lighting, Range/Grade physics panel, and exports with zero console errors.

## Variables
- [BRAND] — E-bike brand name (default: "VeloNord"). Invented industrial e-bike brand
- [BIKE_MODEL] — Featured model series (default: "Series 04 All-Road"). Default loaded e-bike configuration
- [SPEC_TAG] — Drivetrain tagline (default: "Carbon Belt · 85 Nm Mid-Drive"). Technical spec subtitle
- [CURRENCY] — Commission currency (default: "USD"). Currency code for e-bike pricing
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-electric-bike-frame-configurator in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-electric-bike-frame-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-electric-bike-frame-configurator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
