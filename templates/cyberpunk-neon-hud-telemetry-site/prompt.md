# Cyberpunk Neon HUD Telemetry Site

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A razor-sharp nocturnal cybernetic orbital HUD and security operations specimen website for [BRAND] monitoring [ORBIT_SECTOR]. Built on deep carbon ground (#07080D) with electric cyan (#00F0FF), hot signal magenta (#FF2A85), and warning amber (#FACC15) telemetry accents, the interface features precision 45-degree chamfered tactical borders, angular Chakra Petch and JetBrains Mono typography, a live interactive HTML5 Canvas orbital radar and sector scan scope with clickable target locks, an interactive dual-pane Clearance Terminal and 12-node Neural Firewall Matrix with simulated intrusion patching and localStorage state, and crisp synthesized Web Audio HUD tones controlled by a prominent top-bar mute switch.

- Audience: Security operations teams, aerospace telemetry engineers, futuristic developer-tool makers, and UI designers studying sharp high-contrast Cyberpunk HUD craftsmanship.
- Goal: Showcase unmistakable nocturnal cybernetic telemetry craft through live interactive Canvas radar sweeps, precision 45-degree chamfered surfaces, playable terminal-and-firewall operations, and crisp acoustic HUD feedback.
- Tone: Razor-sharp, tactical, nocturnal, and disciplined—exact orbital kilometers, millisecond packet telemetry, node status codes, and disciplined tri-color signal hierarchy with zero calendar years or sci-fi cliché dates.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/chakra-petch (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false }, and @tailwindcss/vite alongside @vitejs/plugin-react.
  - Import @fontsource/chakra-petch (500, 600, 700), @fontsource/space-grotesk (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600, 700) directly in src/main.tsx so every font bundles locally into dist/ with zero external CDN requests.
  - Define precision 45-degree chamfered clip-path utilities (.hud-chamfer, .hud-chamfer-sm, .hud-chamfer-btn) plus SVG corner-bracket framing and ultra-subtle scanline telemetry grid textures (3% opacity, pointer-events: none) in src/index.css.
  - Build src/lib/hudAudio.ts using the Web Audio API to synthesize crisp short cybernetic telemetry sounds—high-precision radar lock chirps, chamfered button micro-ticks, terminal enter blips, magenta alert dual-beeps, and firewall patch chimes—strictly initialized on user gesture and controlled by a visible top-bar HUD Audio On/Off switch.
  - Keep all orbital satellite records, sector scan parameters, firewall node topologies, local terminal command handlers, and HUD design tokens inside src/content.ts, persisting firewall node patch state and locked sector preference in localStorage.

## Variables
- [BRAND] — Fictional orbital security and HUD systems name (default: "KuroNet Orbital Systems"). Fictional cybernetic orbital telemetry and security operations name.
- [TAGLINE] — Tactical operations summary beneath hero display headline (default: "Nocturnal orbital radar sweep, neural firewall routing, and sub-millisecond clearance telemetry engineered for zero-blindspot defense."). Razor-sharp single sentence summarizing the orbital HUD platform.
- [ORBIT_SECTOR] — Fictional orbital constellation sector identifier (default: "Orbital Belt 04 · Sync Ring Alpha"). Fictional space-sector designation shown in eyebrow and footer.
- [PRIMARY_CTA] — Primary header and hero chamfered action button (default: "Access Firewall Matrix"). Smoothly scrolls to the interactive clearance terminal and neural firewall matrix.
- [OPS_EMAIL] — Fictional security operations center email (default: "ops@kuronet-orbital.example"). Use a fictional .example domain.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/cyberpunk-neon-hud-telemetry-site in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/cyberpunk-neon-hud-telemetry-site?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/cyberpunk-neon-hud-telemetry-site · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
