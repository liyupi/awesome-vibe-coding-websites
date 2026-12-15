# Pixel Art Sprite Animation Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A rich dark-charcoal tactile Pixel Art & Sprite Sheet Animation Studio for [BRAND] (opening with '[SPRITE_NAME]', '[CANVAS_DIM]', palette '[PALETTE_NAME]'). Styled like a beloved retro-modern game-dev studio tool (warm dark espresso-slate UI, crisp pixel-perfect nearest-neighbor rendering, golden amber active tool highlights, mint onion-skin indicators), it delivers: (1) Top Studio Bar (Brand, 4 Pre-Loaded Animated Sprites switcher, Canvas Dimension 16×16 / 32×32 / 48×48, Mirror Symmetry H/V toggles, Pixel Grid toggle, Onion-Skin toggle, Undo/Redo, Export Modal), (2) Left Tactile Tool & Retro Palette Rail (10 real pixel tools with shortcut hints + Brush Size 1–3px + Foreground/Background swatches + 5 Curated 16-Color Retro Palettes + custom hex picker), (3) Dominant Center Zoomable Nearest-Neighbor Pixel Canvas displaying the active frame with crisp transparency checkerboard, optional pixel grid, symmetry axis guides, and translucent tinted Onion-Skin prev/next frames, (4) Right Live Animation Preview & Multi-Layer Stack (top: real-time animated sprite preview at 1x/2x/4x on Dark/Light/Tile backdrop with FPS slider 1–24 FPS and Play/Pause; bottom: Multi-Layer panel with add/delete/reorder/merge/visibility/opacity), and (5) Docked Bottom Multi-Frame Animation Timeline (clickable frame thumbnails, Add/Duplicate/Delete/Reorder frames, frame count badge), plus true offline Export (Horizontal Sprite Sheet `.png`, 8x/16x Nearest-Neighbor `.png`, Copyable CSS `@keyframes` sprite code, and JSON Atlas).

- Audience: Indie game developers, pixel artists, retro hobbyists, web animation builders, and game-jam teams.
- Goal: Deliver a genuinely fun, ultra-crisp browser pixel art and sprite animation workstation that works immediately on frame 1 and exports production-ready game assets offline.
- Tone: Tactile indie game-dev craft, crisp pixel perfection, warm retro-modern clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Bundle @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Build a fast pure-TypeScript pixel framebuffer engine (src/engine/pixelEngine.ts) supporting Uint32/hex RGBA layer grids per frame, Bresenham line/rect/ellipse rasterization, stack-based flood fill, 2x2 Bayer dither brush, color lighten/darken shade tool, Horizontal/Vertical mirror symmetry stamping, layer compositing with opacity, and 50-step Undo/Redo + localStorage persistence.
  - Hand-craft 4 genuinely charming, detailed, recognizable multi-frame 32×32 animated sprites in src/content.ts (using compact palette-indexed string grids so they look like real indie game pixel art — NOT random blobs!): (1) Cyber Runner (6-frame energetic neon-visor run cycle with scarf & shadow layers — default on load!), (2) Cozy Campfire (4-frame flickering flame & ember loop with wood logs & glow layers), (3) Retro Mecha Walker (6-frame armored mech walk cycle), (4) Arcane Potion Vial (4-frame bubbling crystal bottle).
  - Enforce `image-rendering: pixelated` and `ctx.imageSmoothingEnabled = false` on ALL canvases (editor canvas, live preview box, timeline frame thumbnails, and exported 8x/16x PNGs & sprite sheets) so pixels are razor-sharp at every zoom level.
  - Implement true offline exports in a clean Export Studio modal: (1) Horizontal Sprite Sheet `.png` download (width = N * W, height = H) at 1x/4x/8x, (2) Current Frame crisp 8x/16x `.png`, (3) Copyable CSS `@keyframes` sprite animation snippet with live mini CSS preview, and (4) JSON Sprite Atlas metadata.
  - Respect prefers-reduced-motion (allow toggling playback cleanly) and ensure zero console errors or horizontal overflow at 1440x900 and 390x844.

## Variables
- [BRAND] — Pixel studio brand name (default: "SpriteForge"). Invented pixel art tool name
- [SPRITE_NAME] — Default sprite project name (default: "Cyber Runner (6f)"). Initial animated sprite preset title
- [CANVAS_DIM] — Default pixel grid size (default: "32×32 px"). Active canvas resolution badge
- [PALETTE_NAME] — Default retro palette name (default: "Neon Arcade 16"). Initial active 16-color swatch set
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/pixel-art-sprite-animation-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/pixel-art-sprite-animation-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/pixel-art-sprite-animation-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
