# Stop-Motion Clay Kitchen Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an irresistibly charming, museum-miniature Three.js Stop-Motion Clay Kitchen Studio for [STUDIO_NAME], shooting '[SHORT_TITLE]' ('[CADENCE_LABEL]', '[AUDIO_LABEL]'). Stage a cozy warm-lit tabletop miniature stop-motion film set (`#1D1815` warm studio dark backdrop framing a sunlit terracotta & cedar miniature ramen kitchen diorama on a dark walnut animation stage): (1) **Hand-Sculpted Procedural Matte Clay Diorama** — generate a procedural fingerprint & subtle clay-grain bump/roughness `CanvasTexture` applied across lovingly composed Three.js clay forms: warm hand-molded cedar counter, speckled ceramic ramen pot on a glowing ember burner, swirled golden clay noodles, halved soft-boiled egg with bright yolk, chopped green scallion rings, stacked bamboo dumpling steamer with lid wiggle, tiny porcelain sake & chili bottles, hanging warm translucent paper lanterns swaying gently, tiled bistro backsplash, and an expressive articulated miniature clay chef (rounded chef toque, rosy cheeks, whisk/ladle arm stirring and chopping on a clay board!); (2) **Authentic `12fps Stepped Stop-Motion` Cadence Switch** — toggle live between `12fps Claymation` (quantizing animation clock AND micro-jittering clay-sculpt steam puffs & slight organic hand-moved pose imperfections!), `24fps Cinema`, and `60fps Silky Smooth` so visitors immediately feel the magic of true frame-by-frame stop-motion; (3) **Charming Clay-Puff Steam & Simmer Physics** — rising matte off-white sculpted clay-cloud puffs expanding, bobbing, and popping gently above the simmering broth pot & bamboo steamer; (4) **3 Cozy Culinary Set Palettes** (`Warm Terracotta Bistro`, `Matcha Tea House`, `Midnight Lantern Izakaya`) transforming lantern glow, clay glazes, tiled backdrop, and studio key lighting; (5) **Automated 18s Short-Film Director Timeline & Free Orbit** — scrubs smoothly across 4 charming miniature camera shots (`00:00 Tabletop Set Establish`, `00:05 Chef Prep & Chop Close-Up`, `00:10 Simmering Pot & Clay Steam Macro`, `00:14 Lantern Warm-Up Orbit`), plus OrbitControls when paused; (6) **Cozy Procedural Marimba + Kitchen Foley (Web Audio)** — whimsical wooden marimba melody, soft simmering broth bubble pops, and playful rhythmic woodblock chopping foley synced to the chef's arm motion; and (7) **Real Offline WebM Short & 2x Studio Still PNG Export** — `MediaRecorder` `.webm` short film (visuals + marimba foley!) plus 2x Miniature Set `.png` export!

- Audience: Creative directors, 3D/motion artists, food & hospitality storytellers, indie game artists, and design lovers.
- Goal: Delight visitors with an extraordinarily tactile, warm 3D stop-motion clay animation set where toggling 12fps stepped claymation and exporting a cozy WebM short feels genuinely magical.
- Tone: Handcrafted cozy miniature cinema: warm terracotta light, tactile thumbprint clay, playful artisanal charm.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 14+ modular TypeScript files across src/clay/ (clayMaterials.ts procedural fingerprint bumpMap & matte clay roughness textures, kitchenSet.ts miniature wooden counter, ceramic pot, noodles, egg, bamboo steamer, tile wall & hanging glowing lanterns, clayChef.ts articulated miniature chef character with toque, ladle-stir & chop kinematics, claySteam.ts rising stepped clay-puff steam spheres & ember glow, stopMotionEngine.ts quantized 12fps/24fps/60fps animation clock, 18s director camera splines & OrbitControls), src/audio/ (foleyMarimba.ts Web Audio cozy marimba + simmer bubbles + wooden chop foley with MediaStreamDestination), src/presets/ (sets.ts 3 culinary lighting & glaze palettes), src/exporters/ (webmExporter.ts), and src/components/ (TopBar.tsx, ClayStage.tsx, SetInspector.tsx, FilmTimeline.tsx, ExportModal.tsx).
  - Open pre-composed at a warm, richly lit 3/4 miniature hero angle (t=5.2s) with the clay chef actively tending the simmering ceramic ramen pot, fluffy clay-puff steam rising into warm lantern light, and clear 12fps Claymation badge active so the first QA screenshot radiates artisanal charm!
  - Verify 12fps/24fps/60fps cadence switching, all 3 set moods, Steam & Lantern sliders, Orbit vs Director mode, Export modal, and zero console errors at 1440x900, 1920x1080, and 390x844 mobile in Playwright.

## Variables
- [STUDIO_NAME] — Clay studio name (default: "ClayFrame"). Invented stop-motion studio name
- [SHORT_TITLE] — Default diorama film (default: "Terracotta Ramen · Miniature Set 04"). Initial miniature set title
- [CADENCE_LABEL] — Frame cadence badge (default: "12fps Claymation · 24fps · 60fps"). Stop-motion FPS modes
- [AUDIO_LABEL] — Soundscape badge (default: "Cozy Marimba + Simmer Foley"). Procedural foley label
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/stop-motion-clay-kitchen-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/stop-motion-clay-kitchen-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/stop-motion-clay-kitchen-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
