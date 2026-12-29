# 3D Modular Vinyl HiFi Turntable Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], an interactive Three.js 3D audiophile belt-drive turntable and matching Class-A vacuum-tube phono stage configurator storefront featuring [DECK_MODEL] crafted in [WORKSHOP_CITY] (pricing in [CURRENCY_SYMBOL], delivery: [LEAD_TIME]). Visitors orbit a sculptural, procedurally modeled 3D turntable with a continuously spinning microgroove vinyl platter and exposed drive belt, switch plinth materials (Oiled American Walnut, Bead-Blasted Anodized Silver, Smoked Nordic Ash), customize carbon-fiber/titanium/brass tonearms and solid brass/steel/tungsten counterweights & record clamps, toggle 33.3/45 RPM speed with realistic platter momentum and articulating tonearm cue animation, audition a local Web Audio API warm analog synth vinyl groove with live dual analog VU meters, and open a bespoke studio specification checkout drawer — all running 100% locally with zero external 3D/audio/CDN assets and zero calendar dates.

- Audience: Audiophiles, vinyl collectors, boutique industrial audio workshops, mid-century luxury product brands, and creative engineers building sunlit 3D hardware storefronts.
- Goal: Let collectors inspect every sculpted material detail of a custom belt-drive turntable and glowing tube phono stage in sunlit 3D, hear warm Web Audio vinyl groove playback shaped by 33/45 RPM and tube warmth controls, review calibrated acoustic specs, and commission a custom build.
- Tone: Mid-century quiet luxury and warm-paper architectural craftsmanship: gallery restraint, tactile timber and machined brass warmth, serene editorial serif cadence, calibrated hi-fi authority.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths resolve cleanly without source maps.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (500, 600, 700) in src/main.tsx and map them in tailwind.config.ts as display/serif, sans, and mono.
  - Centralize all brand variables ([BRAND], [DECK_MODEL], [WORKSHOP_CITY], [CURRENCY_SYMBOL], [LEAD_TIME]), 3 plinth finishes (Oiled American Walnut, Bead-Blasted Anodized Silver, Smoked Nordic Ash — each with mass kg, finish notes, hex swatch, and price delta), 3 tonearm assemblies (Woven Carbon Fiber 9", Satin Titanium 9", Brushed Champagne Brass 10"), 3 counterweight & clamp options (Solid Machined Brass, Bead-Blasted Stainless Steel, Matte Obsidian Tungsten), 3 cartridge/label pressings (Warm Ochre Studio Pressing, Cobalt Jazz Pressing, Sage Ambient Pressing), companion Class-A Tube Phono Stage toggle, and 3 studio checkout accessories in src/content.ts.
  - Build the 3D turntable and companion dual-triode tube phono pre-amp strictly with procedural Three.js geometry and procedural CanvasTextures (warm walnut grain, smoked ash grain, brushed silver metal, concentric specular vinyl microgrooves, printed paper center label, brass knurling), soft sunlit gallery 3-point + warm tube filament point lighting on a light warm-paper pedestal (#F6F1E7 background), smooth OrbitControls with damping, continuous platter angular rotation scaled accurately to 33.3 RPM or 45 RPM, and smooth kinematic tonearm swing onto/off the vinyl record when cueing.
  - Implement a local Web Audio API warm analog vinyl groove synthesizer (src/audio/vinylSynth.ts) producing a mellow mid-century electric-piano/analog-pad chord progression through a gentle WaveShaper tube-warmth stage, tone low-pass filter, subtle filtered vinyl surface dust ambience, and stereo AnalyserNode driving dual analog VU meters. Switching 33.3/45 RPM smoothly shifts playback rate and harmonic warmth; AudioContext initializes strictly on explicit user gesture (Drop Needle / Play) and starts muted on load.
  - Persist plinth finish, tonearm, counterweight/clamp, vinyl pressing, tube phono stage toggle, RPM speed (33 or 45), tube warmth level, and checkout accessories in localStorage keyed by [BRAND].

## Variables
- [BRAND] — Audiophile workshop brand name (default: "PlinthAudio"). Fictional mid-century turntable and hi-fi studio name displayed in the header, plinth badge, and spec checkout.
- [DECK_MODEL] — Flagship belt-drive turntable model (default: "Reference One · Belt-Drive"). Short model identifier shown in the top studio bar and itemized build sheet.
- [WORKSHOP_CITY] — Acoustic workshop location (default: "Zurich · Listening Atelier"). Fictional studio subtitle shown on the spec drawer and subtle footer credit.
- [CURRENCY_SYMBOL] — Currency symbol for pricing (default: "$"). Currency symbol prefixed to base deck price, component upgrades, and checkout total.
- [LEAD_TIME] — Hand-assembly turnaround note (default: "Bench-calibrated in 10–14 days"). Relative delivery estimate displayed inside the checkout drawer (zero calendar dates).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-modular-vinyl-hifi-turntable-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-modular-vinyl-hifi-turntable-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-modular-vinyl-hifi-turntable-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
