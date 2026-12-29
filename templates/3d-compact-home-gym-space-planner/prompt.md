# 3D Compact Home Gym Space Planner

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An interactive Three.js 3D home strength studio and power-rack space planner for [BRAND] in a Tactical Esports dark HUD aesthetic. Visitors dial in room dimensions, snap and rotate strength gear onto vulcanized rubber flooring, test foldable rack deployment, verify barbell and ceiling clearance alerts in real time, and export an itemized equipment bill of materials.

- Audience: Home lifters converting garages or spare rooms, boutique fitness outfitters, personal training studios, and custom strength equipment makers.
- Goal: Provide an unmistakable, zero-friction 3D spatial engineering tool that eliminates fear of buying gear that does not fit while converting builders through an instant itemized equipment loadout.
- Tone: Tactical, razor-sharp, engineered, athletic, and data-dense without visual clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/chakra-petch (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, outDir: 'dist' } for static subpath deployment.
  - Import @fontsource/chakra-petch (500, 600, 700), @fontsource/space-grotesk (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Store all brand metadata, equipment catalog items (dimensions, clearance envelopes, weight lbs, unit price), room presets, flooring materials, and lighting rigs in src/content.ts.
  - Create THREE.WebGLRenderer with antialias: true, alpha: false, powerPreference: 'default' (NEVER set failIfMajorPerformanceCaveat: true), ACESFilmicToneMapping, and PCFSoftShadowMap so hardware and software WebGL render crisply on frame 1.
  - Generate speckled vulcanized rubber tile textures, matte poured concrete walls, oak deadlift inlay, knurled steel roughness maps, and acoustic wall slats procedurally via offscreen HTMLCanvasElement CanvasTexture utilities with zero external assets.
  - Implement Raycaster clicking on 3D equipment meshes to select modules directly in the viewport, highlighting the active footprint with a crisp hyper-volt #C6FF00 tactical frame.
  - Synthesize subtle mechanical click and warning beep Web Audio cues in src/audio.ts only after the first user gesture, controlled by a visible SFX mute/unmute toggle in the header.
  - Include a graceful Canvas2D blueprint fallback only if WebGL context creation fails, and respect prefers-reduced-motion everywhere.

## Variables
- [BRAND] — Equipment studio brand name (default: "IronGrid Foundry"). Fictional strength-equipment and gym layout studio name.
- [TAGLINE] — Short brand positioning line (default: "Engineered steel strength rooms calibrated to the last inch."). Shown in the header tooltip, engineering deck, and footer.
- [UNIT_SYSTEM] — Default display unit label (default: "Imperial (ft / lbs)"). Measurement readout convention shown in the telemetry bar.
- [PRIMARY_CTA] — Primary BOM export CTA label (default: "Export Loadout BOM"). Button opening the itemized equipment bill of materials and floor-load summary.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-compact-home-gym-space-planner in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-compact-home-gym-space-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-compact-home-gym-space-planner · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
