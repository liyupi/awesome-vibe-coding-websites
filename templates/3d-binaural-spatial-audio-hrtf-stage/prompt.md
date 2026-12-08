# 3D Binaural Spatial Audio HRTF Stage

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tactile 360° top-down binaural spatial audio soundstage ([BRAND], default '[SCENE_DEFAULT]', '[ENGINE_BADGE]', '[HEADPHONE_TIP]'). Routes 4 natively synthesized acoustic stems through genuine Web Audio `PannerNode` (`panningModel = 'HRTF'`) nodes so dragging any orb around the listener head audibly orbits sound around your ears while animating crisp acoustic wavefronts on a 60fps polar Canvas.

- Audience: Sound designers, game audio engineers, ambient musicians, spatial computing creators, and Web Audio developers.
- Goal: Create an unforgettable, zero-download spatial audio instrument where moving a glowing orb around a radar head immediately makes sound travel left, right, close, distant, and behind your head.
- Tone: Precision anechoic acoustics studio — calm dark obsidian chamber, crisp polar degree reticles, warm luminous acoustic orbs, and immediate tactile joy.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/inter (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build a genuine Web Audio 3D spatial engine (`src/lib/spatialAudioEngine.ts`) connecting 4 continuous musical/ambient synthesizers (Warm Cello Fifth Drone, Filtered Rain & Wind Chimes, Plucked Pentatonic Harp Arpeggio, Soft Analog Sub Pulse) each through its own `PannerNode` (`panningModel = 'HRTF'`, `distanceModel = 'inverse'`, `refDistance = 1`, `rolloffFactor = 1.4`) into a shared algorithmic stereo room-reverb send + Left/Right `ChannelSplitterNode` -> dual `AnalyserNode` ear meters.
  - Map 2D polar Canvas pointer-drag `(x, y)` coordinates + Elevation slider cleanly to 3D `positionX / positionY / positionZ` and Listener Yaw Rotation (`forwardX / forwardZ`) using `setTargetAtTime` for silky zero-click spatial motion.

## Variables
- [BRAND] — Spatial audio stage brand (default: "AuraField"). Invented binaural audio studio
- [BRAND_SLUG] — Lowercase domain handle (default: "aurafield"). Used in exported scene JSON filename
- [SCENE_DEFAULT] — Initial spatial preset label (default: "Nocturne Chamber · 4 Acoustic Stems"). Loaded spatial mix preset
- [ENGINE_BADGE] — Audio DSP spec badge (default: "Web Audio HRTF 3D · Inverse Distance"). Top rail technical badge
- [HEADPHONE_TIP] — Subtle headphone listening prompt (default: "Headphones Recommended for 360° Binaural Cues"). Gentle studio banner note
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-binaural-spatial-audio-hrtf-stage in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-binaural-spatial-audio-hrtf-stage?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-binaural-spatial-audio-hrtf-stage · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
