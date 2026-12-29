# New Year Firework Calligraphy Brush Toy

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an interactive golden sparkler calligraphy canvas and New Year firework handwriting toy for [BRAND] with a Neo-Chinese nocturnal cinematic aesthetic. The canvas opens pre-populated with a breathtaking glowing golden sparkler calligraphy greeting spelling [DEFAULT_BLESSING] and [SECONDARY_BLESSING] with active falling gravity-physics embers and a vermilion square chop seal ([SEAL_MARK]) so frame zero is immediately luminous and inviting. Visitors can draw velocity-sensitive freehand calligraphy strokes with pointer or touch OR type any English or CJK blessing to ignite its glyph contours in real time with a blazing sparkler tip, switch across three luminous brush palettes (Champagne Sparkler, Vermilion Flame, Starlight Emerald) and three night sky atmospheres, replay the full ignition animation, hear subtle procedural Web Audio sparkler sizzle plus pentatonic chime feedback with an instant mute toggle, share #wish= replay links that automatically animate for recipients, and export watermark-free 60fps WebM replay videos and 2x PNG posters offline in the browser. Zero calendar years or dates anywhere.

- Audience: Everyday visitors, designers, creators, families, and communities looking to hand-write or type luminous New Year sparkler blessings and send shareable animated greeting links or social clips.
- Goal: Deliver an irresistibly tactile, immediately dazzling viral creative toy that works seamlessly at 1440px desktop and 390px mobile touchscreens, runs 100% locally in static hosting with zero backend, and exports real 60fps WebM videos and 2x PNG posters.
- Tone: Warm, poetic, luminous, Neo-Chinese nocturnal elegance blended with playful tactile sparkler physics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static hosting works cleanly from any subpath without shipping source maps.
  - Import self-hosted @fontsource/cormorant-garamond (500, 600, 700), @fontsource/dm-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx, pairing Cormorant Garamond with graceful local CJK serif fallbacks ('Songti SC', 'STSong', 'Noto Serif CJK SC', 'Hiragino Mincho ProN', serif) so typed English and CJK blessings both render crisply offline while keeping dist/ lightweight.
  - Centralize all default variable strings, 3 sparkler brush palettes, 3 nocturnal sky atmospheres, 6 curated English/CJK evergreen blessing presets, and UI labels in a single file src/content.ts.
  - Implement the real-time Canvas 2D sparkler calligraphy & gravity-physics ember engine in src/engine/sparklerEngine.ts supporting velocity-tapered Catmull-Rom freehand strokes, offscreen glyph-contour sampling for real-time English/CJK text ignition, additive-blended spark fountains with gravity/drag/twinkle, background celebratory sky fireworks, deterministic stroke-by-stroke replay, and a pre-populated illuminated hero greeting already glowing on frame zero.
  - Implement pure Web Audio API procedural synthesis in src/engine/audio.ts generating velocity-reactive band-pass noise sparkler crackle/sizzle and warm pentatonic guzheng/celesta chimes on stroke release and firework blooms, strictly initialized after first user gesture and wired to a MediaStreamAudioDestinationNode for optional WebM export muxing.
  - Implement client-side 60fps WebM replay recording via canvas.captureStream(60) + MediaRecorder and clean 2x high-DPI PNG poster export in src/engine/exporter.ts, plus compact quantized UTF-8 base64url #wish= state encoding and automatic replay hydration in src/utils/share.ts.
  - Configure tailwind.config.js with custom font families ('display': Cormorant Garamond, 'sans': DM Sans, 'mono': JetBrains Mono) and custom color tokens matching the Warm Midnight Ink, Molten Gold, Cinnabar Vermilion, and Starlight Emerald palette.

## Variables
- [BRAND] — Atelier or Toy Name (default: "Lanting Spark Atelier"). Displayed in the top bar signature and export filenames.
- [DEFAULT_BLESSING] — Default Hero Blessing (default: "Happy New Year"). Evergreen sparkler calligraphy greeting pre-ignited on load (no calendar years).
- [SECONDARY_BLESSING] — Bilingual Subtitle Blessing (default: "万事顺遂 · Joy & Light"). Secondary poetic English/CJK line glowing softly beneath the main sparkler script.
- [SEAL_MARK] — Vermilion Chop Seal Character (default: "福"). 1 or 2 characters stamped inside the Neo-Chinese vermilion lacquer seal on the canvas.
- [EDITION_STAMP] — Evergreen Edition Caption (default: "Midnight Sparkler Edition"). Short evergreen label displayed on the corner frame and exported poster (no calendar years or dates).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/new-year-firework-calligraphy-brush-toy in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Warm Midnight Ink `#09070C` — Primary nocturnal sky canvas backdrop and studio base surface
- Lacquer Charcoal `#141017` — Top command bar, workbench control panel, and preset card surfaces
- Burnished Ebony `#1E1822` — Elevated input wells, brush selector pills, and interactive hover surfaces
- Gilded Hairline `#362A1F` — Precision 1px structural borders, Neo-Chinese corner filigree, and dividers
- Molten Gold `#F4C869` — Champagne Sparkler primary glow, active highlights, and primary export CTA
- Incandescent Core `#FFF8DC` — White-hot sparkler tip filament and radiant calligraphic centerline
- Cinnabar Vermilion `#E03A26` — Vermilion Flame brush palette, Neo-Chinese chop seal stamp, and accent sparks
- Starlight Emerald `#2CD4A0` — Starlight Emerald brush palette, copy confirmation toast, and celestial aurora glints
- Rice Paper Ivory `#F7F1E3` — High-contrast primary UI headlines and readable light text on dark lacquer
- Warm Smoke `#A79C8E` — Secondary helper labels, brush telemetry, and monospace hash readouts (WCAG AA compliant)

### Typography
- Calligraphic Display & Canvas Script: Cormorant Garamond (OFL), weights 500/600/700
- Workbench UI & Controls: DM Sans (OFL), weights 400/500/600/700
- Sparkler Telemetry & Share Hash: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Expansive canvas-first spacing: 56px top bar on desktop (52px on mobile), 16px studio gutter on desktop (12px on mobile), full-height interactive sky canvas taking ~68% width beside a clean 368px right Calligraphy Workbench panel, and 24px breathing room around the Evergreen Blessing Gallery strip below.
- Radius: Refined Neo-Chinese modern radii: 14px for the midnight canvas stage frame, 10px for workbench control groups and blessing cards, 8px for buttons and inputs, and 3px sharp traditional lacquer corners for the square vermilion chop seal.
- Motion: 60fps HTML5 Canvas 2D sparkler particle simulation with ballistic ember gravity, air drag, additive sparkler-head star flares, velocity-tapered molten gold calligraphy trails, and gentle distant sky firework blooms.
- Motion: Pre-populated animated hero greeting on frame zero: [DEFAULT_BLESSING] and decorative sweeping gold calligraphic flourishes are already brightly illuminated at load while a glowing sparkler ember cursor gently orbits and showers soft sparks across the strokes so first paint is never empty.
- Motion: Real-time stroke-by-stroke ignition replay for both typed English/CJK glyphs and freehand strokes, sweeping an incandescent sparkler head along every contour and triggering a celebratory firework finale.
- Motion: Full prefers-reduced-motion compliance: when reduced motion is enabled, the glowing calligraphy composition, gilded frame, chop seal, and static constellation sparkles render crisply without rapid particle bursts while freehand drawing, typing, and PNG/WebM export remain fully interactive.
- Imagery: 100% procedural HTML5 Canvas 2D pyrotechnic calligraphy art and crisp inline SVG Neo-Chinese chop mark & filigree corner accents: warm midnight horizon gradients, sumi-ink silhouette mountain mist option, additive-blended molten gold/vermilion/emerald sparkler flares, calligraphic stroke halos, and a textured square vermilion seal stamp. Zero external bitmaps, zero stock images, zero emoji.

## Pages & Sections
### [BRAND] — New Year Firework Calligraphy Brush Toy (`index.html`)
1. **Nocturnal Atelier Top Bar** — Left: miniature square vermilion SVG chop icon beside '[BRAND]' and a compact uppercase monospace pill 'SPARKLER CALLIGRAPHY'. Center-right: 'Replay Ignition' button, Web Audio sound toggle (starts muted, labeled 'Sparkler Sound' with live sizzle/chime indicator once unmuted), 'Share #wish' link button (encodes strokes + blessing + palette + seal into compact #wish= URL and shows an Emerald 'Replay Link Copied' badge), 'Save 2x PNG' button, and primary Molten Gold CTA 'Export 60fps WebM'.
   Layout: Sticky 56px top header (#09070C/95 with backdrop blur and 1px bottom border #362A1F). On 390px mobile, simplifies cleanly into a single 52px bar with chop logo + title on the left and >=44px icon buttons for Sound, Share, and Export on the right with zero horizontal overflow.
   Motion: 160ms golden rim hover highlights and subtle ember pulse on the Replay button while an ignition replay is active.
2. **Interactive Sparkler Calligraphy Canvas Stage** — Full-featured interactive HTML5 Canvas 2D midnight sky stage (`touch-action: none`) that opens ALREADY illuminated with a breathtaking golden sparkler calligraphy composition spelling '[DEFAULT_BLESSING]' plus subtle '[SECONDARY_BLESSING]' subtitle, sweeping molten-gold brush flourishes, a traditional square vermilion chop seal ('[SEAL_MARK]') with '[EDITION_STAMP]' in the lower corner, Neo-Chinese double-hairline gilded inner frame, and live drifting embers. Visitors draw directly anywhere on the canvas with mouse, stylus, or finger to paint velocity-sensitive molten sparkler calligraphy that showers gravity-physics sparks and glows with additive light; clicking 'Ignite' from the workbench burns typed English or CJK text stroke-by-stroke across the sky. Floating unobtrusively along the bottom edge of the stage is a slim tactile Canvas Action Bar with: 'Replay', 'Firework Burst' (triggers celebratory background blossoms), 'Undo', 'Clear Sky', 'Reset Hero', and a live subtle monospace readout showing stroke count and active brush palette name. When WebM recording is active, a clean minimal progress pill with a Cancel button overlays the top corner of the stage.
   Layout: Primary ~68% left stage column on 1440px desktop (minimum height 560px–640px, 16:10 or responsive fill with crisp DPR scaling) framed in a 1px Gilded Hairline (#362A1F) border over Warm Midnight Ink (#09070C). On 390px mobile, occupies the top of the viewport cleanly (height ~360px–400px) with full touch-drawing support and a single-row compact action strip right underneath.
   Motion: Continuous 60fps Canvas 2D physics loop combining additive spark fountains, incandescent stroke cooling shimmer, subtle background fireworks, and smooth chronological stroke replay.
3. **Calligraphy & Pyrotechnics Workbench Panel** — Sleek right-hand interactive tool panel with three clean tabs ('Brush & Sky', 'Type Blessing', 'Export & Share'): (1) 'Brush & Sky' — selectable 3 Sparkler Brush Palettes ('Champagne Sparkler', 'Vermilion Flame', 'Starlight Emerald') rendered as rich visual flame cards with color cores and glow previews, Brush Width slider ('Fine Quill' to 'Bold Calligrapher'), Ember Shower Intensity slider, Sky Atmosphere selector ('Warm Midnight', 'Imperial Lacquer', 'Ink Wash Night'), and Vermilion Chop Seal controls (toggle on/off + editable 1–2 char '[SEAL_MARK]' input + editable '[EDITION_STAMP]'); (2) 'Type Blessing' — text input supporting both English and CJK blessings (pre-filled with '[DEFAULT_BLESSING]') plus optional secondary line ('[SECONDARY_BLESSING]'), primary Molten Gold 'Ignite Blessing' button that burns the typed text onto the sky with a live traveling sparkler tip, toggle to 'Keep Freehand Flourishes' vs 'Replace Canvas', and quick evergreen blessing chips ('Happy New Year', '万事顺遂', 'Joy & Light', '岁岁平安', '福星高照', 'Golden Horizons'); (3) 'Export & Share' — 60fps WebM Video Replay Exporter (replays and captures a full 6-second blazing ignition clip locally via MediaRecorder with progress bar), 2x High-DPI PNG Poster download button, Web Audio Sound settings ('Sparkler Sizzle + Chimes' / 'Chimes Only' / 'Muted' + volume slider + 'Test Chime' button), and live '#wish= Shareable Replay Link' box displaying the compact encoded URL and one-click Copy button.
   Layout: Fixed 368px right rail on desktop (>=1024px) in Lacquer Charcoal (#141017) with 1px Gilded Hairline (#362A1F) divider and uncluttered vertical spacing. On mobile (<1024px), sits immediately below the canvas stage with a clean 3-tab segmented switcher (>=44px tap targets) so users can draw, switch palettes, type blessings, and export comfortably on 390px screens.
   Motion: Instant palette switching re-tints live sparks immediately; clicking 'Ignite Blessing' launches the traveling sparkler tip across the canvas within 50ms.
4. **Curated Evergreen Blessing Gallery** — Below the interactive canvas bay, an inviting gallery strip titled 'Ignite a Classic New Year Blessing' with subtitle 'Pick an English or CJK wish to ignite immediately in its signature sparkler palette — then embellish with your own freehand brushwork.' Displays 6 distinct clickable cards: (1) 'Happy New Year' (Champagne Sparkler · Warm Midnight · Seal '福'), (2) '万事顺遂' / 'All Wishes Fulfilled' (Vermilion Flame · Imperial Lacquer · Seal '顺'), (3) 'Starlight & Wonder' (Starlight Emerald · Warm Midnight · Seal '星'), (4) '岁岁平安' / 'Peace Through Every Season' (Champagne Sparkler · Ink Wash Night · Seal '安'), (5) '福星高照' / 'Radiant Fortune Ahead' (Vermilion Flame · Warm Midnight · Seal '福'), and (6) 'Luminous Beginnings' (Starlight Emerald · Ink Wash Night · Seal '光'). Clicking any card loads its blessing, palette, sky atmosphere, and chop seal, smoothly scrolls up to the stage if needed, and ignites it in blazing sparkler fire.
   Layout: 6-column grid on wide desktop (3x2 on standard 1440px desktop, 2-column on tablet, 1-column or clean 2-column compact cards on 390px mobile) inside a max-w-[1400px] container with 1px #362A1F borders.
   Motion: Subtle 180ms gilded border illumination and ember glint transition on card hover.
5. **Local Sparkler Craft Bar & Studio Footer** — Compact 3-column craft strip with Lucide icons summarizing the offline toy mechanics: 'Real-Time Ember Physics' (velocity-sensitive calligraphic brushwork + ballistic spark fountains), 'Shareable #wish= Replays' (self-contained URL hashes that re-ignite your exact strokes for friends), and '60fps WebM & 2x PNG Export' (client-side MediaRecorder clips and crisp poster downloads with zero watermark). Followed by a restrained single-row footer displaying '[BRAND] · [EDITION_STAMP]', keyboard tips ('Space: Replay · Z: Undo · M: Sound · P: Save PNG'), and the optional [CREDIT] link.
   Layout: 3-column horizontal strip collapsing to 1 column on mobile, separated by 1px #362A1F dividers above a 60px footer.
   Motion: Calm and static to preserve visual contrast with the blazing canvas stage above.

## Assets
- icon: Use lucide-react (ISC license) for all UI icons (Sparkles, Flame, Play, RotateCcw, Undo2, Trash2, Volume2, VolumeX, Share2, Check, Download, Film, Image, PenTool, Type, Stamp, Sliders). Never use emoji as UI icons. Document lucide-react in ASSETS.md.
- font: Self-host Cormorant Garamond (@fontsource/cormorant-garamond), DM Sans (@fontsource/dm-sans), and JetBrains Mono (@fontsource/jetbrains-mono), all OFL-1.1, paired with local OS CJK serif fallbacks for CJK blessing rendering without bloating dist/. Never load Google Fonts CDN. Document all Fontsource packages in ASSETS.md.
- image: All nocturnal sky atmospheres, sumi-ink mountain mist silhouettes, golden/vermilion/emerald sparkler strokes, additive gravity-physics ember particles, gilded Neo-Chinese corner filigree, and vermilion lacquer chop seal stamps are drawn procedurally in HTML5 Canvas 2D and inline SVG so 2x PNG and 60fps WebM exports remain crisp and untainted. Document procedural visuals in ASSETS.md.
- video: Downloadable 60fps .webm replay clips are encoded live in the browser via canvas.captureStream(60) and MediaRecorder paired with procedural Web Audio sparkler sizzle and pentatonic chime synthesis. Zero external audio or video files.

## Don'ts
- NEVER include hardcoded calendar years (such as 2024, 2025, 2026, 2027, 2028) or specific calendar dates (such as Jan 1, Dec 31, January 1) anywhere in default blessings, preset gallery cards, chop seals, UI labels, or export filenames. Keep all copy strictly evergreen.
- NEVER load with an empty or dark blank canvas. Frame zero must arrive pre-populated with the illuminated golden sparkler greeting '[DEFAULT_BLESSING]', subtle '[SECONDARY_BLESSING]', gilded frame, vermilion chop seal, and live glowing embers.
- NEVER use real commercial brand names, trademarks, or VibeFather branding inside the toy UI or presets (except the optional [CREDIT] footer link).
- NEVER make external network requests, load CDN scripts or fonts (no fonts.googleapis.com), or bundle external audio/video/image files.
- NEVER ship source maps (set build.sourcemap: false in vite.config.ts) and always configure base: './' with relative asset paths.
- NEVER use generic blue-purple AI gradients, bloated glassmorphism cards, or emoji icons in buttons or toolbars.
- NEVER allow horizontal overflow on 390x844 mobile or allow page scrolling to hijack touch drawing inside the canvas (always apply touch-action: none to the interactive canvas).
- NEVER start Web Audio AudioContext before a user gesture, and never throw console errors if MediaRecorder or AudioContext is unavailable in headless browsers.
- NEVER hide sections with clip-path or opacity: 0 waiting for IntersectionObserver triggers; keep every section visible immediately.
- Always write ASSETS.md at the project root documenting all self-hosted fonts, lucide-react license, and procedural Canvas/Web Audio engines.

---
— Prompt by VibeFather · https://vibefather.ai/t/new-year-firework-calligraphy-brush-toy · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
