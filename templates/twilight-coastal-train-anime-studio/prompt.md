# Twilight Coastal Train Anime Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a luminous, deeply evocative Painterly Twilight Coastal Train Anime Studio for [STUDIO_NAME], opening on '[SCENE_NAME]' ('[CINEMA_SPEC]', '[SOUND_LABEL]'). Render an extraordinary multi-layer painterly anime composition in 60fps HTML5 Canvas2D: (1) **Painterly Sky & Towering Cumulonimbus Clouds** — smooth multi-stop zenith-to-horizon twilight sky continuously interpolated by Sky Hour (`16:30 Golden Afternoon → 18:15 Coral Sunset → 19:00 Violet Twilight → 20:30 Starlit Blue Hour`), populated with rich multi-lobe volumetric painterly cumulus cloud towers featuring warm golden/peach sunlit rims, soft violet shadow bellies, drifting cirrus wisps, twinkling twilight stars, and graceful curved shooting-star streaks with glowing dust tails; (2) **Sparkling Ocean Horizon & Coastal Foreground** — layered undulating ocean swells with hundreds of dancing golden-white sun-ribbon specular glints, distant headland lighthouse silhouette, sunlit concrete seawall promenade, silhouetted utility poles with catenary power cables swaying gently in the sea breeze, lush wind-rustling coastal grasses, and an iconic red-and-white striped railway crossing gate with alternating glowing crimson warning lamps; (3) **Vintage Two-Car Coastal Train Choreography** — crisp detailed vintage sea-green & ivory local electric train with glowing warm passenger windows, pantograph overhead sparks, sunlit metallic roof sheen, and wheel-track shadows gliding majestically past the crossing on schedule (or on-demand via `Send Train` cue!), accompanied by drifting sunlit sakura/breeze petals and subtle cinematic lens flare & film halation; (4) **5 Complete Anime Cinema Presets** (`Seawall Crossing Dusk`, `Blue-Hour Ocean Express`, `Summer Cumulus Sky`, `Blossom Breeze Overpass`, `Starlit Night Local`); (5) **Warm Procedural Anime Soundtrack (Web Audio)** — tender pentatonic warm Rhodes/piano chord melody, gentle stereo filtered ocean surf wash, rhythmic subtle train clack-clack, and authentic soft metallic two-tone railway crossing bell (`ding-ding`) synced automatically when the gate closes; and (6) **20s Storyboard Timeline & Real Export** — interactive scrubbable timeline with timed markers (`Gate Chime`, `Train Pass`, `Shooting Star`, `Sky Dusk Fade`), `16:9 Cinema / 9:16 Vertical` toggle, editable optional subtitle/title card overlay (for anime music-video intros!), and genuine offline `MediaRecorder` `.webm` video (with piano + surf audio) + 2x Wallpaper `.png` export.

- Audience: Lo-fi music video makers, independent animators, visual storytellers, YouTube creators, and creative coders.
- Goal: Deliver an awe-inspiring, heartwarming painterly anime cinema studio where visitors instantly feel the twilight coastal breeze, customize sky/train/subtitles, and export playable WebM clips.
- Tone: Luminous, poetic, nostalgic anime cinema: glowing coral-gold cloud rims, deep twilight blues, gentle coastal serenity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle @fontsource/plus-jakarta-sans (400, 500, 600, 700), @fontsource/cormorant-garamond (500, 600, 700), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 14+ modular TypeScript files across src/anime/ (skyPalette.ts continuous golden-to-starlight atmospheric interpolation, cloudPainter.ts multi-lobe procedural sunlit cumulonimbus cloud renderer with rim highlights & shadow cavities, oceanRenderer.ts animated wave bands & sun-ribbon sparkle engine, coastalStage.ts seawall, distant headland lighthouse, catenary utility lines, blinking crossing gate & swaying foliage, trainActor.ts detailed vintage two-car coastal train with glowing windows & pantograph sparks, atmospherePass.ts shooting stars, drifting petals, cinematic halation bloom & optional anime title-card subtitle overlay, animeEngine.ts 60fps canvas director), src/audio/ (coastalAudio.ts Web Audio warm electric piano + ocean surf + crossing chime + gentle train rhythm with MediaStreamDestination), src/exporters/ (webmExporter.ts), src/presets/ (scenes.ts), and src/components/ (TopBar.tsx, CinemaStage.tsx, AtmospherePanel.tsx, StoryboardTimeline.tsx, ExportModal.tsx).
  - Open pre-scrubbed to a jaw-dropping hero moment (t=6.4s) where the vintage coastal train is framed mid-crossing against glowing coral-gold cumulonimbus clouds, sparkling turquoise-gold waves, blinking crossing lamps, and a fresh shooting star streak across the twilight indigo sky!
  - Verify all 5 sky presets, Sky Hour slider, Train & Meteor cue triggers, 16:9/9:16 modes, Export modal, and zero console errors across 1440x900, 1920x1080, and 390x844 mobile in Playwright.

## Variables
- [STUDIO_NAME] — Studio brand name (default: "SoraReel"). Invented anime cinema studio name
- [SCENE_NAME] — Default twilight scene (default: "Seawall Crossing · Golden Dusk"). Initial atmospheric scene title
- [CINEMA_SPEC] — Cinema duration badge (default: "20s Anime Cut · 60fps"). Frame rate & sequence badge
- [SOUND_LABEL] — Audio badge (default: "Warm Piano + Ocean Surf"). Procedural soundtrack label
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/twilight-coastal-train-anime-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/twilight-coastal-train-anime-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/twilight-coastal-train-anime-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
