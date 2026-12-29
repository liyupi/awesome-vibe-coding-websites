# Indie Mobile App Press Kit Showcase

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A high-converting frosted-daylight launch landing page and interactive press showcase for [BRAND], a calm, local-first indie mobile note-taking app. The hero spotlights three tilted, borderless frosted-glass interactive mobile app frames (with strictly zero commercial smartphone bezels or hardware buttons) paired with a live Daylight/Midnight in-app theme switcher. Below the hero, visitors explore a tactile interactive bento feature grid, a side-by-side app theme reading bar, transparent one-time offline vs encrypted cloud sync pricing cards, a working interactive press kit with local PNG/SVG icon & fact-sheet downloads, and a concise indie FAQ.

- Audience: Design-conscious writers, researchers, indie makers, knowledge workers, and tech journalists evaluating calm local-first mobile productivity software.
- Goal: Let visitors genuinely feel the app's speed, clarity, and dark/light craft directly on the landing page, understand honest one-time vs sync pricing immediately, and give press reviewers one-click access to verified brand assets.
- Tone: Airy, restrained, confident indie craftsmanship — human, direct, zero growth-hacking popups, zero buzzwords.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/instrument-serif (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure base: './' and build.sourcemap: false in vite.config.ts so the static build works cleanly at any subpath.
  - Import @fontsource/plus-jakarta-sans (400, 500, 600, 700, 800), @fontsource/instrument-serif (400), and @fontsource/jetbrains-mono (400, 500, 600) locally in src/main.tsx.
  - Keep all sample notes, bento interactive presets, theme definitions, pricing tiers, press kit blurbs, fact-sheet fields, and FAQ entries in src/content.ts.
  - Implement local client-side PNG (1024x1024 HTML Canvas export), SVG, and TXT Blob downloads for the Press Kit section with zero network requests.

## Variables
- [BRAND] — Indie mobile app name (default: "Looma Notes"). Fictional independent mobile note-taking app brand displayed across the header, hero frames, press kit, and footer.
- [TAGLINE] — Concise product positioning line (default: "Quiet notes that open before the thought fades"). Used in the hero headline and press kit summary.
- [MAKER_CITY] — Independent maker studio city (default: "Copenhagen & Lisbon"). Shown in the press fact sheet and minimal footer.
- [PRIMARY_CTA] — Primary download/preview action text (default: "Get Looma Build"). Label for the main header and hero CTA button that opens the direct download preview sheet.
- [PRESS_EMAIL] — Press and reviewer contact email (default: "press@loomanotes.example"). Shown in the Press Kit section and footer contact line.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/indie-mobile-app-press-kit-showcase in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Glacial Daylight Ground `#F3F6FB` — Primary airy daylight page ground with subtle atmospheric cobalt and coral ambient mesh blooms
- Frosted Glass Panel `#FFFFFF` — Translucent glass cards (74%–86% opacity with 20px backdrop blur) and luminous daylight app viewport surface
- Mist Hairline `#D8E2F0` — Crisp 1px borders framing frosted glass cards, bento cells, and pricing panels
- Obsidian Ink `#0F172A` — Primary headlines, display numbers, and high-contrast body text (WCAG AAA on daylight ground)
- Cool Slate `#475569` — Secondary copy, metadata captions, and subtle UI navigation labels
- Alpine Cobalt `#2563EB` — Primary interactive accent for CTAs, active tabs, selected tags, and hero atmospheric glow
- Glacier Sky Cyan `#0EA5E9` — Secondary luminous tint for audio capture bars, encrypted sync pulse, and light-mesh highlight
- Warm Persimmon Coral `#F97316` — Warm daylight counterpoint appearing in the hero mesh bloom, pinned note pills, and active checklist rings
- Midnight App Canvas `#0B1120` — Deep slate-obsidian surface used exclusively inside the live interactive mobile app frames when Midnight Ink theme is toggled

### Typography
- Product Display & UI: Plus Jakarta Sans (OFL), weights 400/500/600/700/800
- Editorial Quote & Reader Accent: Instrument Serif (OFL), weights 400
- Tokens, Shortcuts & Latencies: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Max-width 1180px centered layout with airy 96px desktop section rhythm (56px on mobile); bento cells spaced with clean 16px–20px gutters and 24px–28px internal glass card padding.
- Radius: Soft optical precision: 28px continuous-feel corners on floating frameless mobile app viewport cards, 20px on frosted bento & pricing cards, 12px on nested UI controls, and 999px pills on badges and segmented theme toggles.
- Motion: Gentle spring-eased perspective lift (300ms cubic-bezier(0.22, 1, 0.36, 1)) when hovering or selecting the tilted left/right mobile app frames, smoothly bringing the hovered screen subtly forward without obscuring the center interactive frame
- Motion: Smooth 260ms cross-fade color and surface transition across all three mobile demo canvases whenever the user toggles between Daylight Paper, Warm Linen, Midnight Ink, and Nordic Slate app themes
- Motion: Crisp micro-interaction detents on checklist completions, simulated voice-note waveform bars, live bento search highlight updates, and clipboard copy toast notifications
- Motion: Full prefers-reduced-motion compliance disabling perspective hover tilt and snapping theme switches cleanly
- Imagery: 100% crisp code-drawn frosted-glass UI cards, vector geometric [BRAND] icon marks (layered translucent folded-sheet emblem), interactive SVG backlink node graphs, procedural audio waveform bars, QR-style geometric SVG preview code, and HTML Canvas rendered 1024x1024 PNG press-kit icons. Strictly zero commercial smartphone bezels, hardware buttons, or external stock photos.

## Pages & Sections
### [BRAND] — Indie Mobile App Launch & Press Kit (`index.html`)
1. **Frosted Floating Top Navigation** — Left: translucent layered-leaf geometric [BRAND] icon SVG + wordmark in Plus Jakarta Sans bold. Center links: 'Features', 'Themes', 'Pricing', 'Press Kit', 'FAQ'. Right: subtle compact Daylight/Midnight app-preview pill toggle + alpine cobalt [PRIMARY_CTA] pill button (opens the Direct Download & Checksum Preview sheet).
   Layout: Floating centered 1140px frosted glass pill bar (56px height, top offset 16px, backdrop-blur-xl, 1px #D8E2F0 border); collapses cleanly to compact mobile menu drawer below 768px.
2. **Hero Showcase & Tilted Interactive Mobile Frames** — Set against a luminous frosted-daylight mesh canvas blending soft Alpine Cobalt (#2563EB/12), Glacier Sky (#0EA5E9/12), and Warm Persimmon Coral (#F97316/10) light blooms over #F3F6FB. Top centered intro stack: glass release pill ('v2.4 · Local-First Mobile App' with pulsing cyan dot), bold tight-tracked headline '[TAGLINE].', crisp 2-line subtitle explaining sub-16ms launch, offline plain-Markdown vault, and distraction-free capture, paired with alpine cobalt [PRIMARY_CTA] button, frosted 'Open Press Kit' anchor button, and an interactive segmented App Theme Preview Switcher ('Daylight Paper' / 'Midnight Ink'). Immediately beneath sits the signature visual anchor: three layered, gently tilted interactive mobile UI viewport frames crafted strictly as clean floating glass app screens (28px radius, crisp 1px translucent specular rim, soft studio shadow — ZERO smartphone bezels, ZERO camera notches, ZERO dynamic islands, ZERO side buttons). Left frame (tilted -5deg): interactive Quick Voice-to-Bullets capture screen with a clickable 'Simulate Voice Capture' button that animates a live waveform SVG and appends a structured bullet note. Center frame (upright, elevated hero focus): fully interactive [BRAND] workspace where visitors click between 3 fictional notes ('Morning Studio Log', 'Design Critique', 'Field Reading'), check/uncheck real checklist items with live progress count, and type/add a quick note bullet inline. Right frame (tilted +5deg): interactive Backlink Constellation mini-graph SVG with clickable tag nodes ('#craft', '#reading', '#daily', '#ideas') highlighting linked notes live. On mobile (< 768px), displays a crisp tab switcher ('Workspace' / 'Voice Capture' / 'Graph') above a single full-width interactive app viewport card with zero horizontal overflow.
   Layout: Centered hero column (max-width 740px) above a wide 1160px 3-frame showcase stage with subtle perspective overlap on desktop and clean tabbed single-frame layout on mobile.
   Motion: Smooth 300ms perspective hover lift on side frames, animated waveform bars on voice capture click, and synchronized 260ms light/dark surface transitions across all three frames.
3. **Interactive Bento Feature Grid** — Section kicker 'CRAFTED FOR SPEED' and headline 'Six quiet details that make writing feel weightless.' Six high-craft frosted glass bento cards with real interactive micro-demos inside: (1) Wide 2-col 'Sub-16ms Local Search' — working search input filtering 5 realistic fictional notes live with highlighted match snippets and monospace latency readout ('3.8 ms local index'); (2) 'Zero-Knowledge Local Vault' — clickable lock-inspect toggle displaying local AES-256-GCM key fingerprint and '0 KB analytics sent' badge; (3) 'Four Curated Reading Themes' — interactive 4-swatch selector ('Daylight Paper', 'Warm Linen', 'Midnight Ink', 'Nordic Slate') that updates both the mini preview card AND the Hero mobile frames globally; (4) 'Instant Markdown Morph' — interactive toggle switching a sample block smoothly between raw Markdown tokens and rendered Instrument Serif typography; (5) 'Offline-First Peer Sync' — clean SVG sync topology showing Mobile, Tablet, and Desktop nodes with live 'Test Sync Pulse' animation button; (6) Wide 2-col 'Fluid Typography & Plain Export' — interactive font-size slider (15px–21px) and typeface switcher ('Instrument Serif' / 'Plus Jakarta Sans') updating a live sample paragraph plus a real '.md' sample download trigger.
   Layout: 12-column bento grid (rows of 7+5, 4+4+4, or 8+4 alternating rhythm) with 18px gutters, crisp 1px #D8E2F0 glass borders, collapsing cleanly to 1-column stack on mobile.
4. **App Theme & Contrast Studio Strip** — Section kicker 'DAY & NIGHT ERGONOMICS' and title 'Tuned for sunlit trains and midnight desks alike.' A sleek full-width interactive split comparison showcase contrasting Daylight Paper (#FFFFFF) and Midnight Ink (#0B1120) reading views side by side via a draggable/clickable split divider slider (0%–100%) or instant toggle pills, displaying live WCAG contrast metrics ('15.4:1 Ink Contrast', 'Zero Halation Dark Surface', '60fps Spring Scroll') and compact technical specs without using any commercial hardware outline.
   Layout: Single wide frosted glass showcase card (1160px) with interactive before/after horizontal split slider and 3-column contrast readout strip beneath.
5. **Transparent Indie Pricing** — Section kicker 'HONEST INDIE PRICING' and title 'Own the app once. Add encrypted sync only if you want it.' Two crisp side-by-side frosted pricing cards plus a clean Monthly / Annual (-30%) pill switch for the sync tier: (1) 'Core Offline' — '$29 one-time · Yours forever': Unlimited local notes & tags, plain Markdown & JSON export, all 4 reading themes, voice-to-bullet capture, lifetime v2 updates, zero account required, button 'Select Core License'; (2) 'Cloud Sync Pass' (highlighted with subtle Alpine Cobalt 1.5px ring and 'Optional Add-On' pill) — '$4 / mo' (or '$34 / yr'): Everything in Core Offline, end-to-end encrypted multi-device sync, 90-day version history snapshots, custom backup schedules, priority indie support, button 'Start Sync Pass'. Both buttons open a transparent local license preview summary drawer (no external checkout). Below the two cards sits a minimal 4-item indie pledge bar ('Zero Venture Lock-In', 'Open Markdown Files', '14-Day Honest Refund', 'Zero Third-Party Trackers').
   Layout: 2-column centered pricing grid (max-width 880px) on desktop, stacked on mobile, with balanced card heights and subtle frosted elevation.
6. **Interactive Press Kit & Media Showcase** — Section kicker 'PRESS & CREATOR KIT' and title 'Everything reviewers need in one clean folder.' Four interactive frosted showcase modules designed specifically for tech journalists, newsletter writers, and creators: (1) 'App Icon & Brand Marks' — previews 3 crisp SVG brand tiles ('Daylight Glass Icon', 'Midnight Obsidian Icon', 'Monochrome Vector Mark'), each paired with real working 'Download 1024px PNG' (rendered via HTML Canvas locally) and 'Download SVG' buttons; (2) 'Palette & Type Tokens' — interactive swatch pills for the core hex palette (#F3F6FB, #2563EB, #0EA5E9, #F97316, #0F172A) where clicking any chip copies its HEX code with an instant 'Copied!' pill confirmation; (3) 'Vetted Press Blurbs' — tabbed switcher ('One-Liner · 18 words', 'Short Pitch · 55 words', 'Maker Story · 110 words') displaying crisp copy about [BRAND] with a one-click 'Copy Blurb' button; (4) 'Reviewer Fact Sheet' — structured technical spec table (Binary Size '14.2 MB', Cold Launch '< 16 ms', Storage 'Local Plain Markdown', Encryption 'AES-256-GCM', Independent Studio '[MAKER_CITY]', Press Contact '[PRESS_EMAIL]') with a working 'Download Fact Sheet (.txt)' button that triggers a real local file download.
   Layout: 2x2 frosted glass studio grid (1160px max width) with crisp monospace labels, interactive copy states, and local download controls.
7. **Indie FAQ & Direct Build Preview Modal** — Section kicker 'COMMON QUESTIONS' with 5 concise expandable accordion items covering plain-Markdown file ownership, why the core app is a one-time purchase, zero-knowledge sync cryptography, desktop/tablet companion compatibility (described generically without real OS/store brand names), and requesting reviewer access via [PRESS_EMAIL]. Also specifies the clean frosted modal opened by [PRIMARY_CTA] / pricing buttons: shows an original geometric SVG QR-style scan pattern, direct local package info ('Mobile Package v2.4 · 14.2 MB · SHA-256 verified'), copyable verification hash, and a local interactive 'Download Sample Spec Pack (.md)' action.
   Layout: Centered 780px accordion list with crisp 1px #D8E2F0 dividers; centered 520px frosted glass modal overlay for the build preview sheet.
8. **Minimal Frosted Footer** — Clean minimal single-row footer over #F3F6FB separated by a 1px #D8E2F0 top hairline: Left shows [BRAND] icon + wordmark + 'Handcrafted in [MAKER_CITY]'; Center lists quick anchor links ('Features', 'Themes', 'Pricing', 'Press Kit', 'FAQ'); Right displays press contact [PRESS_EMAIL] and optional [CREDIT] link. Strictly zero calendar years, zero copyright dates, zero commercial app store logos.
   Layout: Single-row flex bar inside 1160px container, gracefully stacking into 3 compact rows on 390px mobile.

## Assets
- image: 100% code-drawn vector UI artwork, translucent frosted-glass mobile viewport screens (zero commercial phone bezels), geometric [BRAND] icon marks rendered in inline SVG and locally rasterized to 1024x1024 PNG via HTML Canvas for press-kit downloads, interactive SVG backlink constellation graph, animated voice waveform bars, and geometric SVG scan badge. No external image files or stock photography.
- icon: lucide-react (ISC) installed via npm for clean minimalist interface icons (Sun, Moon, Search, Lock, Check, Copy, Download, Sparkles, Mic, Share2, Sliders, ChevronDown, ArrowRight, FileText).
- font: Self-hosted via @fontsource/plus-jakarta-sans, @fontsource/instrument-serif, and @fontsource/jetbrains-mono imported directly in src/main.tsx. Zero CDN font imports.

## Don'ts
- Do not draw any commercial smartphone hardware bezel, dynamic island, top notch, camera bump, home indicator bar mimicking a specific handset brand, or side volume buttons around the mobile demo frames; render pure frameless frosted-glass floating viewport cards.
- Do not mention any real tech, phone, operating system, app store, or note-taking brand names or trademarks (no iPhone, iOS, Android, Apple, Google Play, App Store, Notion, Obsidian, Bear, Craft, etc.).
- Do not include any calendar years or dates (such as 2024, 2025, 2026, 2027, or release/copyright dates) anywhere in the visible UI, sample notes, fact sheet, or footer.
- Do not load external CDN scripts, external fonts, analytics, or remote stock images; keep all icons, fonts, and press-kit downloads 100% local and client-side.
- Do not generate source maps in dist/ and keep dist/ under 20 MB using relative base: './' paths.
- Do not hide any content section at opacity 0 or clip-path inset waiting for an IntersectionObserver trigger; all sections must render visible by default.
- Do not add backend API calls or external form submissions; all theme switches, note edits, and press-kit downloads must work offline in the browser.

---
— Prompt by VibeFather · https://vibefather.ai/t/indie-mobile-app-press-kit-showcase · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
