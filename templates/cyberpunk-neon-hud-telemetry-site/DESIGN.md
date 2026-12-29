---
name: "Cyberpunk Neon HUD Telemetry Site"
rounded: "none"
colors:
  deep_carbon_ground: "#07080D"
  tactical_chassis_surface: "#0E111A"
  recessed_terminal_well: "#05060A"
  electric_cyan_signal: "#00F0FF"
  hot_signal_magenta: "#FF2A85"
  warning_amber: "#FACC15"
  tactical_grid_slate: "#1E293B"
  polar_signal_white: "#E2F1F8"
  muted_telemetry_steel: "#8BA3B5"
typography:
  angular_chamfered_hud_display: { family: "Chakra Petch", weights: [500, 600, 700] }
  tactical_ops_body_briefings: { family: "Space Grotesk", weights: [400, 500, 600] }
  clearance_terminal_orbital_coordinates: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "Crisp tactical instrumentation grid inside a max-w-[1360px] centered layout, disciplined 16px–24px module gutters, tight chamfered border precision, and 60px–80px desktop section rhythm (40px on 390px mobile)."
radius: "Zero soft pill bloat: razor-sharp 45-degree chamfered corner cuts (12px–20px clip-path polygons on chassis panels and 8px chamfers on buttons) paired with 0px sharp inner terminal dividers."
---

# Cyberpunk Neon HUD Telemetry Site — Design System

## Overview
A razor-sharp nocturnal cybernetic orbital HUD and security operations specimen website for [BRAND] monitoring [ORBIT_SECTOR]. Built on deep carbon ground (#07080D) with electric cyan (#00F0FF), hot signal magenta (#FF2A85), and warning amber (#FACC15) telemetry accents, the interface features precision 45-degree chamfered tactical borders, angular Chakra Petch and JetBrains Mono typography, a live interactive HTML5 Canvas orbital radar and sector scan scope with clickable target locks, an interactive dual-pane Clearance Terminal and 12-node Neural Firewall Matrix with simulated intrusion patching and localStorage state, and crisp synthesized Web Audio HUD tones controlled by a prominent top-bar mute switch.

- Audience: Security operations teams, aerospace telemetry engineers, futuristic developer-tool makers, and UI designers studying sharp high-contrast Cyberpunk HUD craftsmanship.
- Tone: Razor-sharp, tactical, nocturnal, and disciplined—exact orbital kilometers, millisecond packet telemetry, node status codes, and disciplined tri-color signal hierarchy with zero calendar years or sci-fi cliché dates.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Carbon Ground** `#07080D` — Primary nocturnal void obsidian backdrop maximizing luminous HUD signal contrast
- **Tactical Chassis Surface** `#0E111A` — Elevated 45-degree chamfered module bay background for radar controls, firewall cards, and spec plates
- **Recessed Terminal Well** `#05060A` — Deeply darkened inner cavity for the HTML5 Canvas orbital radar scope and interactive clearance shell
- **Electric Cyan Signal** `#00F0FF` — Primary tactical telemetry highlight for radar sweeps, nominal relay locks, active borders, and terminal prompts
- **Hot Signal Magenta** `#FF2A85` — High-priority intrusion probe pulse, quarantine alert badges, threat vector strokes, and critical telemetry highlights
- **Warning Amber** `#FACC15` — Caution clearance banners, elevated node load warnings, and orbital drift advisories
- **Tactical Grid Slate** `#1E293B` — Precision 1px structural framing lines, radar range rings, and inactive HUD telemetry dividers
- **Polar Signal White** `#E2F1F8` — Ultra-legible primary display headlines, numeric metrics, and command output text (WCAG AAA on #07080D)
- **Muted Telemetry Steel** `#8BA3B5` — Secondary orbital coordinates, latency notes, and technical body descriptions (WCAG AA on #07080D)

## Typography
- **Angular Chamfered HUD Display** — Chakra Petch (OFL), weights 500/600/700. Self-host the font files.
- **Tactical Ops Body & Briefings** — Space Grotesk (OFL), weights 400/500/600. Self-host the font files.
- **Clearance Terminal & Orbital Coordinates** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: Crisp tactical instrumentation grid inside a max-w-[1360px] centered layout, disciplined 16px–24px module gutters, tight chamfered border precision, and 60px–80px desktop section rhythm (40px on 390px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-crafted cybernetic HUD visualization: live interactive HTML5 Canvas orbital radar scope with phosphor sweep trails, satellite trajectories, and lock-on crosshairs; precision CSS 45-degree chamfered panels with crisp inline SVG corner L-brackets; interactive SVG neural firewall topology conduits; and three bespoke inline SVG tactical schematic plates—zero external imagery or paid rasters.

## Shapes
- Border radius: Zero soft pill bloat: razor-sharp 45-degree chamfered corner cuts (12px–20px clip-path polygons on chassis panels and 8px chamfers on buttons) paired with 0px sharp inner terminal dividers. (token: `none`)

## Components
- Chamfered Orbital HUD Navigation Bar (Sticky 68px tactical bar inside max-w-[1360px] with clean responsive collapse into a chamfered nocturnal ops drawer on 390px mobile while keeping the brand reticle, status badge, and HUD Audio switch accessible with zero overflow.)
- Hero & Real-Time Canvas Orbital Radar Scope (12-column ops command split (5 cols tactical header + KPIs / 7 cols chamfered Canvas orbital radar scope + target lock panel) inside max-w-[1360px]; stacks cleanly on 390px mobile with crisp responsive Canvas radar and touch-friendly sector lock buttons.)
- Interactive Clearance Terminal & Neural Firewall Matrix (12-column dual-pane ops deck (6 cols firewall relay matrix / 6 cols clearance command shell) inside max-w-[1360px]; stacks cleanly on 390px mobile with compact 3×4 or 2×6 touch-friendly relay tiles and zero horizontal overflow.)
- Cybernetic HUD Grammar & Tri-Signal Spec Plates (3-column chamfered spec plates (24px gutters) above a sleek 5-column chamfered swatch bar; stacks cleanly to single-column plates and wrapped swatch grid on 390px mobile.)
- Orbital Ops Colophon & Telemetry Footer (3-column disciplined tactical footer inside max-w-[1360px] with clean margins; collapses cleanly into single column on 390px mobile.)

## Do's and Don'ts
- Don't: No calendar years (no 2024, 2025, 2026, 2077, 2099) or copyright dates anywhere in copy, logs, or footer.
- Don't: No external font CDNs, stock photo hotlinks, remote .mp3/.wav files, third-party APIs, or paid image generation.
- Don't: No blurry pastel glassmorphism or soft consumer rounded-3xl pill cards that dilute razor-sharp 45-degree chamfered Cyberpunk HUD geometry.
- Don't: No unreadable low-contrast neon text; keep primary headings in #E2F1F8 and body text in #8BA3B5 on #07080D / #0E111A for WCAG AA/AAA readability.
- Don't: No real cybersecurity vendors, aerospace agencies, sci-fi franchise IP, or competitor names anywhere in code or copy.
- Don't: No hidden sections gated by opacity: 0 or clip-path IntersectionObserver triggers; every section must render visible on first paint and obey prefers-reduced-motion.
- Don't: No source maps in dist/ (build.sourcemap: false) and always configure Vite with base: './'.
- Don't: Keep all orbital targets, sector locks, firewall nodes, terminal command outputs, and copy centralized in src/content.ts with zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

## Motion
- Snappy zero-overshoot tactical lock transitions (140ms–200ms cubic-bezier(0.2, 0.8, 0.2, 1)) echoing military-grade HUD target acquisition.
- Real-time HTML5 Canvas orbital radar rotates a luminous #00F0FF phosphor sweep wedge at 60fps across concentric range rings and orbiting satellite blips, snapping an animated reticle crosshair onto whichever blip or sector the operator selects.
- Neural firewall SVG conduits pulse cyan data packets under nominal flow and flash magenta warning vectors during simulated probes, halting smoothly under prefers-reduced-motion.
- Every section renders immediately visible on first paint (never hidden via opacity: 0 or clip-path IO traps) and honors prefers-reduced-motion cleanly.

## Imagery
100% pure code-crafted cybernetic HUD visualization: live interactive HTML5 Canvas orbital radar scope with phosphor sweep trails, satellite trajectories, and lock-on crosshairs; precision CSS 45-degree chamfered panels with crisp inline SVG corner L-brackets; interactive SVG neural firewall topology conduits; and three bespoke inline SVG tactical schematic plates—zero external imagery or paid rasters.

## Tone
Razor-sharp, tactical, nocturnal, and disciplined—exact orbital kilometers, millisecond packet telemetry, node status codes, and disciplined tri-color signal hierarchy with zero calendar years or sci-fi cliché dates.

---
— Prompt by VibeFather · https://vibefather.ai/t/cyberpunk-neon-hud-telemetry-site · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
