# Sci-Fi Tactical 3D Arena HUD Sim

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a jaw-dropping, pure-code Three.js Sci-Fi Tactical 3D Arena HUD Sim for [TITLE_NAME], staged in '[SECTOR_LABEL]' ('[MODE_BADGE]', '[HUD_TAG]'). Architect a cinematic dark brutalist sci-fi combat corridor (`#07090E` deep atmosphere, cyan `#00F0FF` & amber-crimson `#FF3355` emissive architectural light strips reflecting on wet dark steel floor panels, angled concrete ribs, armored waist-high cover barriers, and distant reactor core vista): (1) **Detailed First-Person Procedural Weapon Viewmodel** — multi-part sculpted Three.js energy carbine anchored to the camera rig with subtle breathing sway, snappy spring recoil kickback, glowing emissive heat coils, dynamic point-light muzzle flash, bright beam/bolt tracers, and 3 distinct selectable weapon modes (`Pulse Carbine` rapid cyan bolts, `Rail Lance` piercing high-energy amber beam, `Arc Scatter` triple plasma burst); (2) **Animated Patrolling Sentry Drones & Physics Destruction** — floating armored hexagonal sentry drones with glowing optic cores, sweeping scan cones, shield ripple feedback on hit, and satisfying multi-shard explosion + gravity-arcing spark particles on takedown (auto-respawning seamlessly so action never stalls!); (3) **Dual Mode: `20s Cinema Trailer Director` + `Interactive Playable Range`** — defaults smoothly to an exhilarating automated 20-second tactical trailer sequence (banking corridor glide, crisp target lock-on, recoil bursts, mid-air drone shatters, tactical reload beat) AND allows one-click switch to `Interactive Mode` where moving the mouse smoothly aims the reticle across the corridor (NO forced pointer-lock trap!) and clicking fires live shots to rack up combo multipliers; (4) **Razor-Sharp Diegetic Tactical HUD** — clean crisp Canvas/SVG overlay showing dynamic expanding reticle + red hit-confirm `X` flashes, live top-left rotating Radar Minimap tracking actual 3D drone coordinates, bottom-left Shield Integrity arc, bottom-right Magazine & Weapon Switcher (`1 / 2 / 3`), and top-right Combo Score & Arena Lighting Preset (`Cyan Conduit`, `Amber Lockdown`, `Ultraviolet Vault`); (5) **Procedural Sci-Fi Audio (Web Audio)** — punchy frequency-swept laser/rail blasts, crisp tactile hit-confirm chirp, bass explosion thump, and pulsing dark-synthwave combat underscore (with Mute toggle); and (6) **Real Offline Gameplay-Clip WebM & 2x HUD Screenshot Export** — records the combined 3D arena + diegetic HUD + SFX cleanly into a playable `.webm` trailer clip!

- Audience: Game developers, WebGL engineers, sci-fi UI/HUD designers, and interactive creators.
- Goal: Demonstrate peak pure-code Three.js real-time combat, lighting, weapon feel, and diegetic HUD polish that looks like a AAA game trailer on first load and lets users immediately shoot or export WebM clips.
- Tone: High-adrenaline neo-brutalist sci-fi: razor-sharp diegetic HUD geometry, neon reflections on wet metal, visceral recoil.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/chakra-petch (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle @fontsource/chakra-petch (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) locally in src/main.tsx.
  - Architect 14+ modular TypeScript files across src/arena/ (corridorBuilder.ts modular brutalist sci-fi hall with procedural wet metallic floor texture, glowing emissive ceiling strips, cover pillars & 3 lighting themes, weaponRig.ts procedural 3-mode first-person energy weapon with spring recoil, heat vents & muzzle flash, droneManager.ts patrolling hexagonal sentry drones, hit flashes, fragmentation debris & gravity sparks, tracers.ts laser beam & plasma bolt manager, arenaEngine.ts Three.js 60fps loop handling both automated 20s Cinema Trailer choreography and non-locking Interactive Range aiming/firing), src/audio/ (combatAudio.ts Web Audio weapon blasts, hit-confirm chirps, drone shatters & dark synth groove with MediaStreamDestination), src/exporters/ (clipRecorder.ts compositing 3D canvas + tactical HUD canvas for genuine .webm export), and src/components/ (TopBar.tsx, TacticalViewport.tsx, DiegeticHud.tsx, ControlBar.tsx, ExportModal.tsx).
  - Open immediately alive in Cinema Director mode at an electrifying action frame (drones illuminated down the wet neon corridor, sleek energy carbine raised in lower-right foreground, crisp diegetic reticle + radar HUD active, laser tracer sparks mid-air) so the initial QA screenshot looks unmistakably AAA!
  - Verify Cinema vs Interactive mode, all 3 weapons (1/2/3), all 3 arena lighting presets, click-to-shoot drone destruction, HUD toggle, Export WebM modal, and zero console errors at 1440x900, 1920x1080, and 390x844 mobile in Playwright.

## Variables
- [TITLE_NAME] — Arena sim brand (default: "VektorOps"). Invented tactical sim title
- [SECTOR_LABEL] — Arena sector code (default: "CONDUIT 07 · TACTICAL ARENA"). Corridor environment label
- [MODE_BADGE] — Experience modes (default: "Cinema Director + Playable Range"). Dual-mode badge
- [HUD_TAG] — Tactical features (default: "3 Energy Weapons · Live Radar"). Combat HUD badge
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/sci-fi-tactical-3d-arena-hud-sim in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/sci-fi-tactical-3d-arena-hud-sim?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/sci-fi-tactical-3d-arena-hud-sim · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
