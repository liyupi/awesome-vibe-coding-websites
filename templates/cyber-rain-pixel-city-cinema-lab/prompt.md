# Cyber Rain Pixel City Cinema Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an extraordinarily atmospheric, authentic 16-bit Cyber Rain Pixel City Cinema Lab for [STUDIO_NAME], opening on '[SCENE_TITLE]' ('[PIXEL_SPEC]', '[AUDIO_TAG]'). Render ALL scene artwork natively into a crisp low-resolution offscreen pixel framebuffer (`384×216` for 16:9 or `216×384` for 9:16) blitted to the main stage with `imageSmoothingEnabled = false` so every single pixel block is razor sharp: (1) **Multi-Layer Parallax Neon Metropolis** — deep misty skyline silhouettes, mid-ground stilt-towers with lit apartment window clusters, glowing animated vertical & horizontal pixel-art neon signs (original geometric emblems, ramen bowl icons, arrow chevrons, pulsing pixel typography — zero real brands!), warm glowing street-level market stalls with rising pixel steam puffs, and a dramatic arched elevated concrete skyway viaduct; (2) **Living Dynamic Elements** — periodic 5-car illuminated elevated monorail train gliding smoothly across the viaduct casting soft cyan/amber glow pools onto wet railings, multi-depth diagonal pouring pixel rain streaks with animated 3-frame splash ripples on awnings and puddles, shimmering column-displaced vertical neon puddle reflections across wet lower streets, tiny pixel pedestrians carrying glowing cyan/magenta umbrellas, and occasional distant lightning or hovering beacon drones; (3) **5 Complete Pixel City Districts** (`Neon Viaduct Rain`, `Harbor Tram Midnight`, `Rooftop Ramen Fog`, `Overpass Storm Express`, `Amber Arcade Alley`) with distinct pixel palettes (`Cyan-Magenta Nocturne`, `Jade-Amber Drizzle`, `Crimson-Indigo Storm`, `Phosphor CRT`, `Pastel Dawn Vapor`); (4) **Authentic Procedural 8-Bit Chiptune + Rain Web Audio** — triangle-wave bassline, square-wave atmospheric arpeggio chords, soft bit-crushed snare pulse, pink-noise rain bed, and distant low-pass monorail rumble with independent Music / Rain mix sliders & mute; (5) **18s Seamless Loop Cinema Timeline & Director Controls** — tune Rain Density, Wind Slant, Monorail Cadence, Neon Flicker, Camera Drift Pan, CRT Scanline & Vignette overlay, and trigger instant Monorail Pass or Distant Thunder flashes; and (6) **Real Offline WebM Loop & Crisp Pixel PNG Export** — `MediaRecorder` `.webm` video (visuals + 8-bit rain audio!) plus lossless 1x/4x nearest-neighbor PNG wallpaper & sprite palette export.

- Audience: Indie game developers, lo-fi / synthwave YouTube creators, Twitch streamers, pixel artists, and retro-futurist designers.
- Goal: Deliver an instantly hypnotic, authentic 16-bit cyberpunk rain cinema generator that makes visitors want to hit Play, turn on the 8-bit rain synth, and export seamless WebM background loops.
- Tone: Moody 16-bit nocturnal nostalgia: razor-crisp pixel craft, neon-drenched wet asphalt, soothing rain ambiance.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/silkscreen (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle @fontsource/silkscreen (400, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 14+ modular TypeScript files across src/pixel/ (pixelBuffer.ts integer-grid pixel plotting, dithering & bitmap-font helpers, cityBuilder.ts deterministic seeded 5-district multi-layer building/viaduct/stall/signage generator, rainEngine.ts multi-plane diagonal rain, awning drips & puddle ripple rings, reflectionPass.ts wet-asphalt column-rippled neon mirror pass, transitActors.ts elevated monorail cars, umbrella pedestrians, rising steam puffs & distant beacon drones, crtPost.ts optional crisp scanline & phosphor glow overlay, cinemaRenderer.ts 60fps loop composer), src/audio/ (chiptuneRain.ts Web Audio 8-bit lo-fi sequencer + filtered stereo rain + train rumble with MediaStreamDestination), src/exporters/ (webmLoop.ts), src/presets/ (districts.ts), and src/components/ (TopBar.tsx, PixelStage.tsx, DirectorPanel.tsx, LoopTimeline.tsx, ExportModal.tsx).
  - Open immediately alive with the elevated monorail crossing mid-viaduct on frame 0 (e.g. t=4.2s) amid pouring neon rain, glowing reflections, and umbrella pedestrians so the initial capture is packed with cinematic pixel-art richness!
  - Verify crisp pixel rendering, all 5 districts, 16:9/9:16 toggle, CRT toggle, Trigger Train button, Export modal, and zero console errors at 1440x900, 1920x1080, and 390x844 mobile in Playwright.

## Variables
- [STUDIO_NAME] — Studio name (default: "BitNoir"). Invented pixel-cinema studio name
- [SCENE_TITLE] — Default city scene (default: "Sector 9 · Neon Viaduct Rain"). Initial pixel district title
- [PIXEL_SPEC] — Resolution badge (default: "384×216 · 16-Bit Crisp"). Internal pixel framebuffer label
- [AUDIO_TAG] — Soundscape label (default: "8-Bit Lo-Fi + Rain"). Audio engine label
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/cyber-rain-pixel-city-cinema-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/cyber-rain-pixel-city-cinema-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/cyber-rain-pixel-city-cinema-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
