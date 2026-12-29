---
name: "Interactive File Dropzone Uploader"
rounded: "full"
colors:
  architectural_blueprint_mist: "#EBF0FC"
  deep_royal_cobalt: "#1D4ED8"
  signal_tangerine: "#FF4F2B"
  telemetry_emerald: "#059669"
  midnight_slate_ink: "#0E1629"
  ceramic_pure_surface: "#FFFFFF"
  obsidian_dark_stage: "#0A0F1D"
  refractive_glass_aura: "#1E1B4B"
typography:
  display_headings_dropzone_prompt_telemetry_numbers: { family: "Outfit", weights: [500, 600, 700, 800] }
  ui_controls_file_names_status_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  byte_throughput_chunk_counters_code_drawer: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Balanced single-screen studio layout: 56px slim top bar, generously scaled centered uploader stage (max-w-[680px] uploader inside a max-w-[1120px] architectural canvas mat), 16px internal card breathing room, and compact 12px control strips beneath so the interactive dropzone and live chunk queue sit cleanly above the fold on 1440x900 desktop and fit cleanly with zero horizontal overflow at 390x844 mobile."
radius: "Tactile precision corners: 24px studio stage mat, 22px outer dropzone shell, 16px dashed magnetic inner drop chamber, 14px file queue rows, 10px control buttons, and 9999px status pills."
---

# Interactive File Dropzone Uploader — Design System

## Overview
Build [BRAND], a museum-grade standalone atomic UI component studio showcasing [COMPONENT_NAME]: a single generously scaled, centered interactive magnetic drag-and-drop file uploader tailored for [ACCEPT_DOMAIN]. The workspace presents the playable component immediately above the fold on a vivid architectural studio stage surrounded only by minimal backdrop, preset, trigger, and copyable code drawer controls—zero multi-section marketing clutter.

- Audience: Frontend developers, UI engineers, design-system maintainers, and indie builders who want to experience, test, and copy a tactile magnetic file dropzone with chunked transfer states.
- Tone: Industrial-precision, luminous, tactile, and focused—like a clean physical inspection bench for one flagship interactive input component.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Architectural Blueprint Mist** `#EBF0FC` — Default luminous light studio canvas with crisp precision gridlines and energetic cool clarity
- **Deep Royal Cobalt** `#1D4ED8` — Strong structural hero color for primary progress bars, active blueprint accents, and center vector file card
- **Signal Tangerine** `#FF4F2B` — Primary accent ([PRIMARY_ACCENT]) powering magnetic drag aura, active toggle indicators, and media file badge
- **Telemetry Emerald** `#059669` — Completed upload checkmarks, verified checksum pills, and 3D mesh file card badge
- **Midnight Slate Ink** `#0E1629` — High-contrast primary typography on light ceramic surfaces
- **Ceramic Pure Surface** `#FFFFFF` — Default Ceramic uploader card surface with layered physical shadows and crisp #CBD5E8 hairlines
- **Obsidian Dark Stage** `#0A0F1D` — Dark backdrop canvas mode paired with #131B2E elevated cards and bright #F1F5FF ink
- **Refractive Glass Aura** `#1E1B4B` — Glass backdrop deep indigo-cobalt-coral mesh gradient showcasing frosted translucent dropzone surfaces

## Typography
- **Display Headings, Dropzone Prompt & Telemetry Numbers** — Outfit (OFL), weights 500/600/700/800. Self-host the font files.
- **UI Controls, File Names & Status Copy** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Byte Throughput, Chunk Counters & Code Drawer** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Balanced single-screen studio layout: 56px slim top bar, generously scaled centered uploader stage (max-w-[680px] uploader inside a max-w-[1120px] architectural canvas mat), 16px internal card breathing room, and compact 12px control strips beneath so the interactive dropzone and live chunk queue sit cleanly above the fold on 1440x900 desktop and fit cleanly with zero horizontal overflow at 390x844 mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn SVG and CSS craft: three sculpted multi-layer vector file cards with miniature wireframe artwork inside the drop chamber, architectural dot-and-crosshair canvas backdrop, animated chunk progress gauges, and crisp file-type badges. User-selected local image files dynamically display client-side object-URL thumbnails inside their queue row.

## Shapes
- Border radius: Tactile precision corners: 24px studio stage mat, 22px outer dropzone shell, 16px dashed magnetic inner drop chamber, 14px file queue rows, 10px control buttons, and 9999px status pills. (token: `full`)

## Components
- Slim Studio Top Bar (56px slim top bar (max-w-[1280px] mx-auto px-4 sm:px-6) with clean 1px translucent hairline divider. Collapses neatly on 390px mobile without crowding or overflow.)
- Centered Magnetic Dropzone & Live Chunk Queue Stage (Centered stage container (max-w-[1120px] w-full mx-auto rounded-[24px] p-4 sm:p-8) framing the centered uploader card (max-w-[640px] w-full mx-auto). Above the fold on 1440x900 desktop, both the magnetic levitating chamber and the 3-row chunked queue are crisply visible without scrolling; at 390px mobile, queue metadata stacks neatly into two clean lines per row with >= 40px action buttons.)
- Interactive Sample Triggers & Studio Preset Bar (Centered control dock (max-w-[1120px] w-full mx-auto mt-4 flex flex-col gap-3) adapting automatically across Light, Dark, and Glass backdrops, with responsive flex-wrap alignment on 390px mobile.)
- Collapsible Bottom Code Drawer (Docked bottom sheet container (max-w-[1120px] w-full mx-auto rounded-t-[20px] border) with max-h-[380px] scrollable monospace viewer, isolated horizontal scroll on `<pre>`, and full responsive width on 390px mobile.)

## Do's and Don'ts
- Don't: Do NOT build a multi-section SaaS marketing landing page, feature comparison matrix, testimonials, pricing tiers, or promotional footer—keep the entire experience focused strictly on the single centered interactive uploader studio.
- Don't: Do NOT write external CDN URLs (cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com, fonts.googleapis.com, fonts.gstatic.com) anywhere in index.html, CSS, TypeScript modules, or inside copyable code drawer strings.
- Don't: Do NOT use href='./' or bare directory links; use semantic <button> elements or href='#' with event.preventDefault() for every interactive control.
- Don't: Do NOT render any calendar years, release dates, or date stamps anywhere in the interface or sample filenames; use only file sizes, chunk counts, percentages, and transfer speeds (e.g. '18.4 MB/s', '19 / 34 chunks').
- Don't: Do NOT mention VibeFather, real cloud storage brands, or proprietary UI kit names anywhere in the studio UI, copy, or copyable code.
- Don't: Do NOT connect to any live backend endpoint or external upload API; perform all file inspection and chunk simulation 100% locally in the browser.
- Don't: Do NOT load external audio files; synthesize all subtle tactile clicks and completion chimes via Web Audio API only after a user gesture, with a visible mute toggle.
- Don't: Do NOT emit source maps in production builds (build.sourcemap: false) and ensure zero console errors or horizontal overflow at 390x844 mobile and 1440x900 desktop.

## Motion
- Hover-levitating file card fan: three sculpted inline SVG file cards (.FIG Cobalt, .MP4 Tangerine, .GLB Emerald) rest in a tight stack at idle, then fan apart on hover (left -14deg translate(-34px, -10px), center translateY(-20px) scale(1.06), right +14deg translate(34px, -10px)) with spring easing (stiffness 340, damping 24).
- Magnetic drag-over resonance: pointer coordinates drive subtle 3D card tilt (±5deg) and a radial spotlight under the cursor; active drag-over (real OS drag or 'Simulate Drag-Over' toggle) pulls the dashed perimeter inward with a vivid Cobalt-to-Tangerine animated stroke pulse and spring lift.
- Chunked progress telemetry: segmented progress bar fills smoothly per completed 256 KB chunk with a subtle specular shimmer sweep, transitioning cleanly into an animated checkmark draw on completion or an elastic horizontal micro-shake on validation rejection / network interruption.
- All tilt, fan-out, pulse, and drawer transitions degrade gracefully to crisp instant or opacity-only states when prefers-reduced-motion is enabled.

## Imagery
100% code-drawn SVG and CSS craft: three sculpted multi-layer vector file cards with miniature wireframe artwork inside the drop chamber, architectural dot-and-crosshair canvas backdrop, animated chunk progress gauges, and crisp file-type badges. User-selected local image files dynamically display client-side object-URL thumbnails inside their queue row.

## Tone
Industrial-precision, luminous, tactile, and focused—like a clean physical inspection bench for one flagship interactive input component.

---
— Prompt by VibeFather · https://vibefather.ai/t/interactive-file-dropzone-uploader · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
