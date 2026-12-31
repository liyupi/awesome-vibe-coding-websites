---
name: "3D Classical Violin Luthier Anatomy Lab"
rounded: "full"
colors:
  archival_cremona_parchment: "#F6F0E4"
  linen_specimen_paper: "#EDE4D3"
  deep_walnut_ink: "#231A14"
  venetian_oil_varnish: "#8E2E1E"
  amber_resin_ochre: "#B87A2A"
  aged_ebony_charcoal: "#4A3C32"
  soundpost_spruce_sage: "#3A6856"
typography:
  museum_monograph_titles_workshop_wordmark_section_headers_certificate_calligraphy: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  interactive_bench_controls_editorial_luthier_prose_anatomy_descriptions: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  string_frequencies_hz_spruce_graduation_mm_chladni_eigenmodes_certificate_serials: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Spacious editorial monograph proportions: 1320px max-width hero split studio (min-h-[760px] desktop with 24px gutters) transitioning into calm 1200px archival sections separated by 1px hairline walnut rules (`rgba(35, 26, 20, 0.12)`) and 88px vertical padding on desktop, 52px on mobile."
radius: "Fine bookbinding and archival instrument tolerances: 2px-4px crisp paper-plate corners on charts, tables, and the bench certificate; 8px subtle tactile corners on string pads and varnish swatches; 999px minimal pills for view modes and camera angles."
---

# 3D Classical Violin Luthier Anatomy Lab — Design System

## Overview
Build a museum-grade interactive Three.js 3D Cremonese master-luthier violin acoustic anatomy, X-Ray cutaway, and live bowed-string resonance studio for [BRAND], highlighting the [MODEL_NAME] concert violin crafted by [MASTER_LUTHIER]. On a serene warm-paper luxury editorial canvas, visitors inspect a procedurally sculpted 3D flamed-maple and spruce violin with toggleable Concert Solid, X-Ray Cutaway, and Exploded Layers revealing the internal bass bar, soundpost, and corner blocks, play individual G/D/A/E strings with real harmonic Web Audio bowed-string and pizzicato synthesis, tune spruce plate graduation thickness and oil varnish finishes (Amber Cremona, Venetian Crimson, Antique Honey) while observing live Chladni nodal patterns and tap-tone frequency response curves, and export a printable archival luthier bench certificate.

- Audience: Conservatory string players, luthiers, acoustic physicists, classical instrument collectors, and editorial design enthusiasts exploring how carved wood architecture creates violin resonance.
- Tone: Museum monograph, warm archival Italian craft, lucid acoustic science — refined editorial restraint with crisp physical figures, zero clichés, and zero calendar dates.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Archival Cremona Parchment** `#F6F0E4` — Primary page ground, warm museum display stage, archival editorial canvas
- **Linen Specimen Paper** `#EDE4D3` — Elevated acoustic bench cards, chart wells, certificate inner panels
- **Deep Walnut Ink** `#231A14` — Primary serif headlines, body copy, crisp anatomical lines, high-contrast chart labels
- **Venetian Oil Varnish** `#8E2E1E` — Signature vermilion-crimson varnish accent, active frequency peaks, primary editorial CTA
- **Amber Resin Ochre** `#B87A2A` — Warm amber rosin accents, soundpost highlight, certificate brass hairline borders
- **Aged Ebony Charcoal** `#4A3C32` — Secondary engineering captions, axis ticks (>= 11px full opacity), table headers
- **Soundpost Spruce Sage** `#3A6856` — Live Helmholtz A0 and active string resonance indicators, acoustic pass badges

## Typography
- **Museum monograph titles, workshop wordmark, section headers, certificate calligraphy** — Cormorant Garamond (OFL), weights 400/500/600/700. Self-host the font files.
- **Interactive bench controls, editorial luthier prose, anatomy descriptions** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **String frequencies Hz, spruce graduation mm, Chladni eigenmodes, certificate serials** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Spacious editorial monograph proportions: 1320px max-width hero split studio (min-h-[760px] desktop with 24px gutters) transitioning into calm 1200px archival sections separated by 1px hairline walnut rules (`rgba(35, 26, 20, 0.12)`) and 88px vertical padding on desktop, 52px on mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Three.js 3D classical violin geometry + CanvasTexture wood/varnish PBR maps + procedural Chladni nodal canvas + engraved-style inline SVG acoustic curves and anatomical plates. Zero external image or audio files. The 3D violin must exhibit master-luthier sculptural proportions: classical upper/C-waist/lower bout outline extruded and arched with true 3D curtate-cycloid dome relief on both top and back plates, crisp cutout f-holes with round circular eyes and center nicks, fine double-line black-white-black inlaid purfling following the edge margin, procedural straight-grain alpine spruce top texture and two-piece bookmatched tiger-flame maple back texture, sculpted maple rib garland with interior spruce end/corner blocks and willow linings, asymmetrical carved spruce bass bar glued inside the bass bout, cylindrical spruce soundpost (anima) standing between top and back behind the treble bridge foot, carved maple neck terminating in a spiral helical volute scroll with hollow pegbox and 4 turned ebony pegs, ebony fingerboard cantilevered over the upper bout, cutout maple concert bridge, ebony tailpiece with fine tuner, sculpted ebony chinrest, and four distinct gauge strings (G, D, A, E) passing accurately from pegs over nut, fingerboard, and bridge to tailpiece.

## Shapes
- Border radius: Fine bookbinding and archival instrument tolerances: 2px-4px crisp paper-plate corners on charts, tables, and the bench certificate; 8px subtle tactile corners on string pads and varnish swatches; 999px minimal pills for view modes and camera angles. (token: `full`)

## Components
- Archival Workshop Navigation Header (Sticky 60px warm parchment translucent bar (`rgba(246, 240, 228, 0.88)`, `backdrop-filter: blur(10px)`, `1px solid rgba(35, 26, 20, 0.12)`). On 390px mobile, display crest, [BRAND] wordmark, stop-audio toggle, and compact 'Certificate' button cleanly on one line with zero duplicated camera dropdowns and zero horizontal overflow.)
- Hero 3D Violin X-Ray Anatomy Stage & Live Resonance Bench (Centered 1360px studio grid (`grid-cols-1 lg:grid-cols-[1fr_420px] gap-6`, desktop stage `min-h-[680px]`, mobile 3D viewport `430px` tall followed cleanly by the camera/view-mode pill bar and stacked playable string console, tuning controls, and live tap-tone SVG curve with zero overlap).)
- Chladni Tap-Tone Modal Resonance Laboratory (1200px centered container on subtle Linen Specimen Paper tonal band (`#EDE4D3`) bounded by 1px hairline top/bottom walnut rules, 2-column 5/7 grid on desktop, clean stacked layout on mobile.)
- Sequential Cremonese Internal Anatomy Plates (1200px centered editorial spread on Archival Cremona Parchment: top interactive 2-view SVG plate + active detail dossier strip, followed by a crisp 3-or-4 column numbered specimen index grid (single column on mobile), all labels >= 11px at full contrast.)
- Archival Luthier Bench Certificate & Export Dossier (Centered 1120px archival certificate plate with double hairline border (`1px solid rgba(35,26,20,0.22)` outer + inset Amber Resin Ochre rule), 2-column desktop split (left measurement dossier & maker signature line, right live studio render preview & offline export actions), stacking cleanly on mobile with ALL measurement rows preserved.)
- Archival Workshop Colophon Footer (1200px centered container with 1px top walnut rule, 3-column desktop grid, stacked mobile layout with generous 44px vertical padding.)

## Do's and Don'ts
- Don't: NEVER use PMREMGenerator, HalfFloatType/FloatType render targets, EffectComposer post-processing, or external HDRI/EXR/GLTF/audio URLs — keep WebGL 100% stable with zero black screens or console errors under headless Chromium/SwiftShader.
- Don't: NEVER include any hardcoded calendar years or historical/modern dates (such as 1715, 1737, 2024, 2025, 2026, 2027, or dated copyright/certificate stamps) anywhere in copy, maker labels, serial numbers, or footer.
- Don't: NEVER mention any real historical or modern violin makers, luthiers, or musical instrument brands anywhere in UI copy, labels, comments, or alt text.
- Don't: NEVER hide the live Tap-Tone Frequency Response curve behind a collapsed tab on first load — keep both the playable G/D/A/E strings and the live frequency spectrum visibly anchored right beside the 3D violin bench.
- Don't: NEVER duplicate camera preset controls on mobile or hide the Bench Certificate measurement grid on mobile viewports.
- Don't: NEVER render tiny unreadable axis or diagram labels below 11px or low-contrast pale text on parchment; keep every label >= 11px in Deep Walnut Ink or Aged Ebony Charcoal.
- Don't: NEVER auto-play Web Audio on initial page load; initialize AudioContext strictly on an explicit user click of a string pad, arpeggio, or tap-plate control.
- Don't: NEVER use external CDNs, Google Fonts links, analytics scripts, or backend endpoints; ship minified static files in dist/ with base: './' and build.sourcemap: false.
- Don't: NEVER hide sections with clip-path or zero opacity awaiting IntersectionObserver; all content must be visible by default.
- Don't: NEVER mention VibeFather inside the site UI except the optional [CREDIT] footer link.

## Motion
- Smooth damped 3D transitions (0.75s cubic-bezier) between Concert Solid, X-Ray Cutaway (where the spruce top plate smoothly turns translucent amber-glass to showcase the internal bass bar, soundpost, corner blocks, and rib linings), and Exploded Luthier Layers (where top plate, bridge/strings, bass bar, soundpost, rib garland with blocks, and flamed-maple back glide apart along the vertical acoustic axis).
- Real-time 3D transverse vibrating-string animation whenever a user bows or plucks G3, D4, A4, or E5, coupled with subtle glowing acoustic pulse ripples emanating from the bridge feet and f-holes.
- Smooth interactive pointer orbit, zoom, and four damped camera viewpoints (Front Bench, Soundpost X-Ray, Carved Scroll, Flamed Back) with gentle optional turntable drift.
- Live Chladni sand-grain particle convergence animation on mode change or thickness adjustment; strictly respect prefers-reduced-motion by settling instantly to crisp static nodal contours and disabling idle turntable rotation.

## Imagery
100% procedural Three.js 3D classical violin geometry + CanvasTexture wood/varnish PBR maps + procedural Chladni nodal canvas + engraved-style inline SVG acoustic curves and anatomical plates. Zero external image or audio files. The 3D violin must exhibit master-luthier sculptural proportions: classical upper/C-waist/lower bout outline extruded and arched with true 3D curtate-cycloid dome relief on both top and back plates, crisp cutout f-holes with round circular eyes and center nicks, fine double-line black-white-black inlaid purfling following the edge margin, procedural straight-grain alpine spruce top texture and two-piece bookmatched tiger-flame maple back texture, sculpted maple rib garland with interior spruce end/corner blocks and willow linings, asymmetrical carved spruce bass bar glued inside the bass bout, cylindrical spruce soundpost (anima) standing between top and back behind the treble bridge foot, carved maple neck terminating in a spiral helical volute scroll with hollow pegbox and 4 turned ebony pegs, ebony fingerboard cantilevered over the upper bout, cutout maple concert bridge, ebony tailpiece with fine tuner, sculpted ebony chinrest, and four distinct gauge strings (G, D, A, E) passing accurately from pegs over nut, fingerboard, and bridge to tailpiece.

## Tone
Museum monograph, warm archival Italian craft, lucid acoustic science — refined editorial restraint with crisp physical figures, zero clichés, and zero calendar dates.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-classical-violin-luthier-anatomy-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
