# 3D Christmas Handbell Choir Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an extraordinarily tactile, resonant **Three.js 3D Playable Christmas Brass Handbell Choir & Carol Sequencer Studio** ('[CHOIR_NAME]') performing a holiday recital dedicated to [RECIPIENT_NAME] from [SENDER_NAME] with program note '[PROGRAM_NOTE]'. Styled like a candlelit Baroque winter conservatory (`#12070A` recital hall burgundy shadow, `#210D12` velvet music-stand panels, `#7E1122` deep crimson padded choral tablecloth, `#ECC25E` mirror-polished cast-brass handbells, `#FFF2CC` flickering taper candlelight & acoustic shockwave gold, `#1E4D3B` holly & pine table runner), architect 24+ modular TypeScript files: (1) **15 Accurately Scaled 3D Cast-Brass English Handbells on Candlelit Velvet Table** — lathe-turned metallic PBR brass bells spanning 2 full octaves (`C4` through `C6`, physically larger & deeper on the left, smaller & brighter on the right!) fitted with black looped leather handles, brass clappers, engraved note badges hovering subtly on hover/play, flanked by flickering beeswax taper candles, holly sprigs, and warm concert bokeh; (2) **Expressive Lift-Swing-Ring 3D Physics & Expanding Golden Sound Ripples** — clicking any 3D bell OR pressing mapped keyboard keys (`A–L`, `W–P`) lifts the bell smoothly off the padded velvet, snaps a crisp wrist-flick arc, spawns expanding luminous **Golden Acoustic Ring Waves + Spark Motes** tuned in hue/radius to pitch, and supports real `Hand Damp` (press Space to damp ringing bells onto the velvet!); (3) **Physical-Modeling Modal Brass Bell Synthesizer** — lush Web Audio additive/FM modal bell engine modeling true bronze partial ratios (`0.5` hum, `1.0` fundamental, `1.2` minor-third tierce, `2.0` nominal, `3.0` shimmer), subtle strike transient, stereo panning left-to-right matching the 3D table, and warm cathedral convolution/feedback reverb; (4) **5 Auto-Performed Holiday Carols + Interactive Piano-Roll Carol Sequencer** — press `Perform Carol` to watch all 15 3D bells magically rise and dance in 3D harmony across 5 original festive carol arrangements, OR toggle open the sleek **16-Step Piano-Roll Composer** to write & loop your own original handbell carol (`BPM`, `Hall Reverb`, `Lighting Mood`: `Candlelight`, `Cathedral Blue`, `Golden Eve`); and (5) **Shareable Musical `#gift=` Dedication Link, 2x Embossed Recital Program PNG & 20s Synced-Audio Recital `.webm` Export**!

- Audience: Music lovers, families, holiday choir fans, interactive audio enthusiasts, and gift senders wanting a playable musical Christmas experience.
- Goal: Make clicking a single gleaming 3D brass bell feel and sound so gloriously rich—and watching all 15 bells dance through a carol so enchanting—that users immediately play and share it.
- Tone: Warm candlelit concert resonance: mirror-bright cast brass, plush crimson velvet, shimmering bronze harmonics, and refined recital elegance.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/playfair-display (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }. Split three into a dedicated vendor chunk.
  - Bundle pure-Latin @fontsource/playfair-display (600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 24+ modular TypeScript files across src/choir/ (bellScale.ts 15 tuned pitches C4-C6 with physical bell radii, heights, keyboard bindings & 5 festive carol note charts, bellGeometry.ts detailed lathe-turned brass handbell profile, leather loop handle & clapper, recitalHallStage.ts padded crimson velvet choral table, holly pine runner, flickering beeswax taper candles & warm hall bokeh, acousticRings.ts expanding golden 3D sound shockwaves & shimmer particles on bell strike, choirEngine.ts Three.js controller with pixelRatio <= 1.5, OrbitControls, raycasted bell strikes, lift-flick-damp spring kinematics & 3 hall cameras), src/audio/ (handbellSynth.ts modal bronze overtone Web Audio synthesizer with stereo table panning, hall reverb & damp envelope + MediaStreamDestination), src/store/ (choirStore.ts with custom piano-roll pattern & #gift= URL codec), src/exporters/ (exportRecital.ts 20s Synced-Audio Recital WebM + 2x Embossed Recital Program PNG), and src/components/ (RecitalHeader.tsx, BellStageViewport.tsx, CarolAndPianoRollDock.tsx, ProgramGiftModal.tsx, ExportModal.tsx).
  - Open immediately on the gleaming 15-bell candlelit crimson table from an elevated conductor's hero view with gentle candle flicker, subtle note hints, and a prominent golden 'Perform Carol' & 'Click Bells or Press A–L' invitation.
  - Include a rich playable Canvas2D 15-bell fallback when WebGL2 is unavailable, zero console errors, zero calendar years, and zero <a href='./'> links.

## Variables
- [CHOIR_NAME] — Handbell choir title (default: "Winter Ringers Choir"). Invented holiday handbell ensemble
- [RECIPIENT_NAME] — Concert honoree name (default: "Clara"). Printed on the embossed recital program
- [SENDER_NAME] — Recital giver signature (default: "Nora & Sam"). Signed on the musical gift dedication
- [PROGRAM_NOTE] — Concert program dedication (default: "May clear brass harmonies fill your winter with peace and joy."). Message displayed on the embossed program card
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-christmas-handbell-choir-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-christmas-handbell-choir-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-christmas-handbell-choir-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
