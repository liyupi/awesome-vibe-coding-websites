---
name: "Team Year-End Award Trophy Stage"
rounded: "full"
colors:
  obsidian_ceremony_void: "#070609"
  smoked_bronze_console: "#120E12"
  carved_basalt_surface: "#1B1519"
  brushed_champagne_brass: "#E8C478"
  specular_crystal_glint: "#FFF0CE"
  ceremony_velvet_crimson: "#B92038"
  warm_alabaster_ink: "#F6F0E6"
  honed_limestone: "#A79A8D"
  verified_ceremony_emerald: "#34C785"
typography:
  ceremonial_engraving_stage_titles_certificate_headers: { family: "Cinzel", weights: [600, 700] }
  studio_controls_tribute_citations_roster_ui: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  honoree_sequence_numbers_export_metrics_hotkeys: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport zero-scroll stage shell (100vw x 100dvh) keeping the sculpted 3D crystal trophy majestically framed in the primary visual field; floating top bar inset 14px-20px, collapsible right Engraving Studio panel 384px wide on desktop (inset 16px from right edge with rounded architectural glass frame), and bottom ceremony action dock floating 18px above the lower edge. On 390px mobile, top 60% showcases the centered 3D trophy above a compact action dock and expandable bottom sheet with >=44px touch targets."
radius: "Museum-grade architectural rounding: 18px on the Engraving Studio panel and recipient ceremony placard, 14px on silhouette selector tiles and bottom action dock, 9999px on preset chips and hotkey pills, finished with 1px rgba(232, 196, 120, 0.25) champagne hairlines."
---

# Team Year-End Award Trophy Stage — Design System

## Overview
A prestigious Three.js 3D sculpted optical crystal and brushed-brass annual team award trophy engraving and gala ceremony stage for [BRAND], presented by [HOST_ORG] for [EVENT_TITLE]. Typing a recipient name (default [DEFAULT_RECIPIENT]), award category (default [DEFAULT_AWARD]), team, and tribute citation updates illuminated 3D crystal face engraving and brushed-brass pedestal inscriptions live under sweeping volumetric stage spotlights. Includes three switchable sculpted 3D silhouettes (Faceted Obelisk, Celestial Star, Laurel Crest), one-click Ceremony Reveal with synthesized Web Audio orchestral chord + banquet applause + 3D golden confetti rain, preloaded 8-honoree ceremony lineup with CSV import and localStorage persistence, shareable #gift= recipient ceremony links, 60fps WebM reveal clip capture, crisp offline 2x PNG certificate poster exports, fullscreen Stage Mode, and single-file src/content.ts branding.

- Audience: Corporate event teams, founders, engineering and design managers, and people-operations leaders hosting year-end award ceremonies on big screens or sending personalized digital award moments to remote teams.
- Tone: Prestigious, sculptural, warm, and deeply celebratory—fine watchmaking and architectural glass craft framed in black-tie gala theater.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Ceremony Void** `#070609` — Full-bleed gala stage backdrop and deep theatrical chamber floor
- **Smoked Bronze Console** `#120E12` — Translucent header, floating ceremony dock, and collapsible engraving studio glass surface
- **Carved Basalt Surface** `#1B1519` — Elevated honoree cards, silhouette selector tiles, and studio form fields
- **Brushed Champagne Brass** `#E8C478` — Primary metallic finish for 3D trophy bevels, brass pedestal plaque, filigree dividers, and active accents
- **Specular Crystal Glint** `#FFF0CE` — Luminous laser-etched crystal engraving ink, specular rim catchlights, and hero ceremony headings
- **Ceremony Velvet Crimson** `#B92038` — Secondary theatrical accent for stage rim spotlight cones, Trigger Ceremony Reveal CTA, and crimson confetti foil
- **Warm Alabaster Ink** `#F6F0E6` — High-contrast primary readable text across studio controls, citation plaques, and honoree rosters
- **Honed Limestone** `#A79A8D` — Secondary field labels, department subtitles, hotkey caps, and quiet architectural rules
- **Verified Ceremony Emerald** `#34C785` — Copied #gift= link confirmation, saved honoree badge, and export completion toast

## Typography
- **Ceremonial Engraving, Stage Titles & Certificate Headers** — Cinzel (OFL), weights 600/700. Self-host the font files.
- **Studio Controls, Tribute Citations & Roster UI** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Honoree Sequence Numbers, Export Metrics & Hotkeys** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport zero-scroll stage shell (100vw x 100dvh) keeping the sculpted 3D crystal trophy majestically framed in the primary visual field; floating top bar inset 14px-20px, collapsible right Engraving Studio panel 384px wide on desktop (inset 16px from right edge with rounded architectural glass frame), and bottom ceremony action dock floating 18px above the lower edge. On 390px mobile, top 60% showcases the centered 3D trophy above a compact action dock and expandable bottom sheet with >=44px touch targets.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Three.js WebGL 3D crystal & brushed-brass sculptures illuminated by a code-generated PMREM golden studio environment map, live high-DPI CanvasTexture crystal & pedestal engravings, volumetric spotlight cones, bespoke inline SVG laurel emblem, and offline Canvas-rendered 2x PNG formal gala certificate posters—zero external photos or HDR downloads.

## Shapes
- Border radius: Museum-grade architectural rounding: 18px on the Engraving Studio panel and recipient ceremony placard, 14px on silhouette selector tiles and bottom action dock, 9999px on preset chips and hotkey pills, finished with 1px rgba(232, 196, 120, 0.25) champagne hairlines. (token: `full`)

## Components
- Floating Ceremony Stage Top Bar (Fixed top overlay (top: 14px, left: 16px, right: 16px, max-width 1440px centered, 58px desktop height). On 390px mobile, simplifies cleanly into brand crest + honoree quick-prev/next + sound/share/studio icons with zero horizontal clipping or wrapping overflow.)
- Full-Bleed Three.js 3D Sculpted Crystal & Brass Trophy Stage (Absolute full-viewport canvas (inset: 0, width: 100%, height: 100%, devicePixelRatio clamped <= 2). On desktop when the right Studio panel is open, offsets camera framing subtly left (target X shift) so the trophy stays optically centered in the open stage canvas; re-centers smoothly to X=0 when Studio is collapsed, in Fullscreen Mode, or on 390px mobile portrait.)
- Stage Honoree Tribute Placard & Ceremony Reveal Banner (Floating translucent obsidian glass placard (max-width 360px on desktop, bottom-left inset 24px above lower stage floor; compact collapsible or tidy lower card on 390px mobile above the dock) with 1px champagne hairline and generous padding.)
- Bottom Floating Ceremony Action Dock (Floating pill bar (bottom: 18px, optically aligned with the 3D stage center on desktop; full-width 12px-inset bar on 390px mobile with >=44px tap targets and compact labels so nothing overflows).)
- Collapsible Live Engraving Studio Panel (Floating right glass panel on desktop (width: 384px, top: 84px, bottom: 18px, right: 16px, internal vertical scroll); on 390px mobile renders as a smooth slide-up 78dvh bottom sheet triggered from the top bar 'Studio' button so the 3D trophy remains the unobstructed hero on mobile load.)
- Recipient #gift= Presentation & Unboxing Mode (Full-bleed centered 3D stage framing with minimal floating recipient greeting & action pills at bottom center, completely responsive across desktop and 390px mobile.)

## Do's and Don'ts
- Don't: Never include any hardcoded four-digit calendar years or specific calendar dates anywhere on the 3D crystal engraving, brass pedestal plaque, certificate PNG export, #gift= card, sample honoree citations, or stage headers—always keep every label evergreen (e.g. 'Annual Honors Ceremony', 'New Year Awards', 'This Year').
- Don't: Never reference any real commercial brand, trademark, celebrity name, or recognizable real-world award statue silhouette—all three 3D trophy sculptures, honorees, and organizations must be 100% original and fictional.
- Don't: Never mention VibeFather anywhere in the UI, sample honorees, #gift= share screen, or exported certificates except the optional discrete [CREDIT] footer link inside the Studio drawer.
- Don't: Never call any backend API, external database, analytics service, external audio file, external HDRI, or font/script CDN—all 3D geometry, reflections, audio synthesis, #gift= hash encoding, and PNG/WebM exports must operate 100% locally offline.
- Don't: Never ship source maps (build.sourcemap must be false), never copy src/ into dist/, and always use relative asset paths (base: './') with zero console errors at 1440x900 desktop and 390x844 mobile.
- Don't: Never open with blank engraving fields, an unlit flat gray 3D mesh, or a modal obscuring the sculpted crystal trophy; the illuminated 3D trophy engraved for [DEFAULT_RECIPIENT] under volumetric spotlights must render immediately on first paint.
- Don't: Never leave WebGL textures or geometries leaking during live typing; always reuse or cleanly dispose offscreen CanvasTextures and geometries on silhouette switches and unmount.
- Don't: Never use clip-path or zero-height hidden containers waiting for IntersectionObserver to reveal content; all visible stage HUD and panels must render immediately.

## Motion
- Velvety 60fps Three.js ceremonial turntable rotation (0.20 rad/s) paired with pointer-drag 360-degree crystal inspection, inertial damping, and subtly sweeping volumetric stage spotlight cones.
- Live engraving shimmer sweep: editing recipient name, award category, or team triggers a crisp 500ms golden laser-etch sheen across the crystal engraving facet as the updated high-DPI CanvasTexture refreshes seamlessly.
- One-click Ceremony Reveal choreography (4200ms timeline): volumetric spotlights converge tightly onto the trophy, camera glides smoothly through a heroic 360-degree showcase arc, crystal rim luminescence swells, and 280 instanced metallic gold-and-crimson foil confetti ribbons rain through the light beams.
- Silhouette swap transition: switching between Faceted Obelisk, Celestial Star, and Laurel Crest spins and elevates the new sculpture onto the obsidian plinth over 480ms with elastic settle and a soft crystalline Web Audio chime.
- Full prefers-reduced-motion compliance: pauses turntable auto-spin (still allowing manual drag), swaps silhouettes via clean crossfade, omits heavy camera orbit and confetti rain, and preserves instant legible reveals.

## Imagery
100% procedural Three.js WebGL 3D crystal & brushed-brass sculptures illuminated by a code-generated PMREM golden studio environment map, live high-DPI CanvasTexture crystal & pedestal engravings, volumetric spotlight cones, bespoke inline SVG laurel emblem, and offline Canvas-rendered 2x PNG formal gala certificate posters—zero external photos or HDR downloads.

## Tone
Prestigious, sculptural, warm, and deeply celebratory—fine watchmaking and architectural glass craft framed in black-tie gala theater.

---
— Prompt by VibeFather · https://vibefather.ai/t/team-year-end-award-trophy-stage · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
