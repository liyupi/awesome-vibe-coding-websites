# 3D Japanese Moss Garden Pavilion

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade **3D Interactive Kyoto Cedar Pavilion & Moss Garden Architectural Experience** for '[PAVILION_NAME]' designed by '[ARCHITECT_STUDIO]' in '[DISTRICT]'. Full-viewport Three.js architectural scene featuring rich procedural geometry: cedar timber engawa veranda with mortise-and-tenon posts, warm glowing shoji lattice screens, curved clay kawara roof eaves, undulating emerald moss mounds, basalt stepping stones, a raked karesansui white gravel court (click/drag on gravel sends gentle concentric rake wave animations!), a slender sculpted Japanese maple tree with falling seasonal leaves/snowflakes, and a working animated bamboo shishi-odoshi fountain that tips periodically triggering a crisp procedural Web Audio hollow bamboo knock + gentle water trickling. Minimal floating museum HUD lets visitors switch **4 Atmospheric Seasons** (`Spring Mist` / `Summer Dappled Sun` / `Autumn Crimson Maple` / `Winter Quiet Snow`), adjust **Sun Azimuth**, jump between **5 Curated Architectural Views** (`Engawa Veranda`, `Garden Overlook`, `Roof Joinery Close-up`, `Koi Stone Basin`, `Aerial Plan`), toggle **2D Architectural Floorplan & Timber Joinery Blueprint Drawer**, open a peaceful **Private Tea Visit Reservation Drawer**, and record a **15s Cinematic Orbit WebM / 2x PNG Postcard**.

- Audience: Architects, hospitality brands, cultural museums, and lovers of serene interactive 3D craftsmanship.
- Goal: Showcase museum-level real-time 3D architectural warmth, lighting, seasonal atmosphere, and Web Audio acoustic serenity.
- Tone: Wabi-sabi architectural poetry: warm hinoki cedar, quiet emerald moss, unhurried editorial serif typography.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Self-host all @fontsource font packages imported in src/main.tsx; zero external font or CDN requests.
  - Architect 20+ modular files across src/scene/ (GardenCanvas.tsx Three.js renderer with ACESFilmicToneMapping & soft shadow maps, pavilionModel.ts cedar engawa/shoji/kawara roof joinery, mossAndGravel.ts undulating moss mounds + interactive raycast gravel ripples + stepping stones, mapleAndWeather.ts seasonal foliage & rain/leaf/snow particle system, bambooFountain.ts animated shishi-odoshi pivot), src/audio/ (gardenAudio.ts procedural bamboo knock + gentle brook), src/components/ (MuseumHud.tsx, FloorplanModal.tsx, VisitReservationDrawer.tsx, FilmExporter.tsx).
  - Start with warm golden-hour Autumn/Spring dappled light illuminating the cedar veranda and moss garden with zero obscuring modal overlays.
  - In any copyable code snippet (HTML+GSAP / Remotion TSX / CSS), ALWAYS write clean ESM package imports (e.g. `import gsap from 'gsap'` or `import { useCurrentFrame, interpolate } from 'remotion'`) and NEVER write external CDN URLs (no jsdelivr, unpkg, cdnjs, or fonts.googleapis strings anywhere in source).
  - Zero console errors, zero calendar years, zero trademarked brand names, and zero <a href='./'> links. Ensure crisp responsive layout on both 1440x900 desktop and 390x844 mobile viewports.

## Variables
- [PAVILION_NAME] — Pavilion name (default: "Koke-An Pavilion"). Architectural sanctuary name
- [ARCHITECT_STUDIO] — Architecture studio (default: "Aoki & Timber"). Invented architecture practice
- [DISTRICT] — Location (default: "Higashiyama, Kyoto"). Geographic setting
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-japanese-moss-garden-pavilion in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-japanese-moss-garden-pavilion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-japanese-moss-garden-pavilion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
