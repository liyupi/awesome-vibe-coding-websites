---
name: "3D Year in Review Memory Museum"
rounded: "full"
colors:
  warm_alabaster_paper: "#F6F1E7"
  honed_roman_travertine: "#E5DAC7"
  espresso_umber_ink: "#1E1915"
  burnished_museum_brass: "#B88946"
  warm_gallery_amber: "#F0B66B"
  moonlit_skylight_slate: "#1A2438"
  terracotta_exhibition_accent: "#C4563F"
  warm_limestone_muted: "#6F6457"
typography:
  museum_exhibition_titles_plaque_headers: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  curator_studio_stories_gallery_hud: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  month_01_12_indices_coordinates_timer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh WebGL architectural gallery viewport with generous 20px desktop / 12px mobile safe-area inset margins for floating warm-paper frosted HUD bars, keeping the central 72% travertine nave perspective, framed monthly artworks, and vaulted skylight unobstructed."
radius: "Refined museum-catalogue geometry: 14px for floating Warm Alabaster Paper HUD docks and Bay Curator Studio drawers, 10px for bay selectors and exhibition persona switches, 999px for chapter badges and tour controls, framed with delicate 1px rgba(184, 137, 70, 0.32) brass borders and soft architectural elevation shadows."
---

# 3D Year in Review Memory Museum — Design System

## Overview
A serene, museum-grade Three.js 3D warm-lit architectural travertine limestone and glass Year-in-Review Memory Museum for couples, families, or teams. Visitors stroll smoothly in first-person or launch a guided architectural walkthrough across 12 curated monthly gallery bays (Month 01 through Month 12) displaying customizable framed procedural vector artworks plus optional private local-browser photo uploads, engraved brushed-brass milestone plaques, and reflection stories illuminated by warm amber track spotlights beneath a moonlit vaulted glass skylight. Clicking any bay edits its title, story, tag, color accent, or photo live; all edits serialize cleanly into shareable #wrapped= tour URLs, paired with gentle procedural Web Audio felt-piano museum chords, offline 60fps walkthrough WebM recording, crisp 2x PNG exhibition souvenir card export, and a clean 390px mobile drawer.

- Audience: Couples celebrating a shared year together, families curating seasonal memories, creative studios publishing a team retrospective, and designers sharing interactive #wrapped= New Year keepsake links.
- Tone: Architectural museum luxury, warm travertine stone and archival cream paper paired with burnished brass and hushed midnight skylight serenity — refined, tactile, editorial, and deeply personal, never dark-void gamer UI or cluttered.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Alabaster Paper** `#F6F1E7` — Archival passe-partout artwork mats, translucent frosted-paper Curator HUD cards, and exported 2x PNG exhibition souvenir card stock.
- **Honed Roman Travertine** `#E5DAC7` — Primary 3D gallery architectural walls, recessed monthly alcove piers, monolithic stone benches, and warm limestone diffuse textures.
- **Espresso Umber Ink** `#1E1915` — High-contrast WCAG AA typography on warm-paper HUD chrome, dark bronze shadowbox frame inner lips, and architectural mullion ironwork.
- **Burnished Museum Brass** `#B88946` — Engraved monthly milestone plaques, bevelled artwork outer frames, recessed wall shadow-gap trim, active tab highlights, and 1px hairline HUD borders.
- **Warm Gallery Amber** `#F0B66B` — 2700K ceiling track-spotlight volumetric cones, wall-wash glow above each framed piece, recessed floor pathway strips, and floating dust motes.
- **Moonlit Skylight Slate** `#1A2438` — Nocturnal glass barrel-vault sky backdrop beyond the skylight glass and panoramic rotunda garden window, balancing the warm stone interior.
- **Terracotta Exhibition Accent** `#C4563F` — Featured bay indicator accents, subtle recording REC pulse dot, and signature architectural art pigment swatch.
- **Warm Limestone Muted** `#6F6457` — Secondary plaque captions, bay navigation coordinates, focal telemetry, and quiet museum colophon copy.

## Typography
- **Museum Exhibition Titles & Plaque Headers** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Curator Studio, Stories & Gallery HUD** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Month 01–12 Indices, Coordinates & Timer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh WebGL architectural gallery viewport with generous 20px desktop / 12px mobile safe-area inset margins for floating warm-paper frosted HUD bars, keeping the central 72% travertine nave perspective, framed monthly artworks, and vaulted skylight unobstructed.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn Three.js WebGL warm-lit architectural travertine limestone and glass museum interior (procedural Canvas2D honed travertine wall bump/roughness textures, specular GLSL limestone floor reflection shader, 12 recessed colonnade alcoves, ribbed timber-and-stone ceiling beams, continuous barrel-vaulted glass skylight opening to a starlit moonlit sky, monolithic travertine benches, and circular Moonlight Atrium Rotunda with sculptural brass New Year armillary); 12 bespoke procedural modernist vector Canvas2D gallery artworks per exhibition plus engraved brushed-brass plaques; optional 100% client-side local photo framing; and 2x HTML Canvas editorial keepsake gallery card export.

## Shapes
- Border radius: Refined museum-catalogue geometry: 14px for floating Warm Alabaster Paper HUD docks and Bay Curator Studio drawers, 10px for bay selectors and exhibition persona switches, 999px for chapter badges and tour controls, framed with delicate 1px rgba(184, 137, 70, 0.32) brass borders and soft architectural elevation shadows. (token: `full`)

## Components
- 3D Warm-Lit Travertine Limestone & Glass Skylight Museum Architecture (Fixed full-bleed 100vw x 100dvh WebGL canvas (z-index 0) behind lightweight pointer-events-none warm-paper HUD overlays. Default Grand Nave perspective frames the sweeping central stone nave symmetrically with illuminated left and right monthly bays leading straight to the moonlit glass rotunda at both 1440x900 desktop and 390x844 mobile.)
- 12 Curated Monthly Gallery Bays, Procedural Framed Artworks & Engraved Brass Plaques (Six symmetrically spaced recessed travertine bays along the West colonnade (Months 01–06 or alternating odd/even progression cleanly numbered 01–12 down the nave) so strolling forward naturally reveals chapters Month 01 through Month 12 in intuitive chronological rhythm.)
- Top Architectural Museum Header, Exhibition Persona Switcher & Guided Tour Bar (Centered floating frosted warm-paper glass header at top (max-width 1360px, 16px inset desktop; clean compact 12px inset layout on 390px mobile with zero horizontal overflow).)
- Bottom 12-Month Gallery Timeline, 4 Camera Views & Export Dock (Desktop / Mobile Drawer) (Desktop: centered floating warm-paper glass dock (bottom 20px, max-width 1280px, 1px Burnished Brass hairline border). Mobile (<768px): compact floating bottom bar + smooth frosted bottom sheet capped at 74dvh with zero horizontal scroll.)
- Interactive Bay Curator Studio, Local Photo Framing & Exhibition Metadata Drawer (Non-blocking floating warm-paper architectural sheet anchored at right above the desktop dock with generous padding and legible Espresso Umber Ink contrast; seamless tab inside mobile drawer below 768px.)
- Gentle Procedural Felt-Piano Museum Web Audio & Quiet Colophon (Quiet bottom-left colophon on desktop (clear of the dock) and tucked cleanly inside the drawer footer on mobile.)

## Do's and Don'ts
- Don't: Never write or display any hardcoded calendar years (no four-digit year numbers anywhere) or specific calendar month/day strings in titles, museum plaques, exhibition banners, bay stories, presets, keepsake cards, code comments, or copy; always use evergreen Month 01–12, Spring–Winter Chapters, This Year, and Happy New Year.
- Don't: Never include any real museum names, commercial luxury brands, trademarked artwork reproductions, or real people's names anywhere in the scene, UI copy, or code; use only invented names from src/content.ts.
- Don't: Never upload local user-selected photos anywhere over the network — keep FileReader / ObjectURL image loading strictly inside local browser memory and clearly inform users that photos stay private on their device.
- Don't: Never render a cold dark-void corridor or flat untextured grey walls; preserve the luminous Warm Alabaster Paper (#F6F1E7), Honed Roman Travertine (#E5DAC7), Espresso Umber Ink (#1E1915), Burnished Museum Brass (#B88946), Warm Gallery Amber (#F0B66B), and Moonlit Skylight Slate (#1A2438) architectural luxury atmosphere.
- Don't: Never load external CDN scripts, Google Fonts links, third-party MP3/WAV audio files, stock photos, or make any backend/API network requests.
- Don't: Never emit source maps, copy src/ into dist/, exceed 20 MB in dist/, or leave console errors at 1440x900 desktop or 390x844 mobile.
- Don't: Never open to a blank or dark screen or block frame one with an onboarding modal — frame one must immediately reveal the warm-lit travertine limestone gallery nave, glowing amber artwork spotlights, framed monthly vector artworks, and moonlit glass skylight.
- Don't: Never start Web Audio before a user gesture or throw unhandled AudioContext errors in headless browsers.
- Don't: Never scatter editable text, exhibition packs, or monthly bay stories across React or Three.js components — centralize all HUD copy, all 3 twelve-month exhibition packs, pigment swatches, camera labels, and variable defaults in a single src/content.ts.

## Motion
- Immediate serene frame-one architectural launch: the camera opens at Grand Nave vantage looking down the warm-lit Roman travertine limestone gallery colonnade with all 12 glowing amber spotlight bays receding symmetrically toward the moonlit glass Atrium Rotunda, subtle specular floor reflections shimmering across honed limestone, and delicate golden dust motes drifting softly through warm spotlight cones.
- Fluid First-Person Stroll & Click-to-Focus Bay Glide: visitors walk smoothly with WASD/Arrow keys and drag-look inertia, step cleanly between Month 01 and Month 12 via timeline pills or Left/Right keys, or click any framed artwork in 3D to trigger a silky 950ms damped cubic-bezier camera glide right into an ideal museum viewing stance in front of that piece while its overhead amber spotlight blooms warmly.
- Hands-Free Guided Walkthrough Tour: toggling 'Guided Tour' glides the camera like a Steadicam architectural documentary down the central aisle, pausing organically at each monthly gallery bay (Month 01 through Month 12) while displaying a restrained subtitle ribbon of that chapter's milestone title and reflection note before culminating at the Moonlight Atrium Rotunda New Year toast plinth.
- Instant Live Curation & Local Photo Framing: editing a bay's title, story note, place tag, or pigment swatch updates both its 3D Canvas2D modernist vector artwork and engraved brushed-brass wall plaque in real time (60ms debounce); dropping or choosing a local photo frames it cleanly inside the 3D archival passe-partout mat instantaneously in browser memory; respects prefers-reduced-motion by softening walk bob, dust drift, and transition speed.

## Imagery
100% code-drawn Three.js WebGL warm-lit architectural travertine limestone and glass museum interior (procedural Canvas2D honed travertine wall bump/roughness textures, specular GLSL limestone floor reflection shader, 12 recessed colonnade alcoves, ribbed timber-and-stone ceiling beams, continuous barrel-vaulted glass skylight opening to a starlit moonlit sky, monolithic travertine benches, and circular Moonlight Atrium Rotunda with sculptural brass New Year armillary); 12 bespoke procedural modernist vector Canvas2D gallery artworks per exhibition plus engraved brushed-brass plaques; optional 100% client-side local photo framing; and 2x HTML Canvas editorial keepsake gallery card export.

## Tone
Architectural museum luxury, warm travertine stone and archival cream paper paired with burnished brass and hushed midnight skylight serenity — refined, tactile, editorial, and deeply personal, never dark-void gamer UI or cluttered.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-year-in-review-memory-museum · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
