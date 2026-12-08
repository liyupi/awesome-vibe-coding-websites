# Custom Mechanical Keyboard Atelier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A boutique CNC-milled mechanical keyboard atelier flagship website for [BRAND] unveiling [MODEL_NAME] ([CITY_STUDIO]), anchored by 4 original Nano Banana studio photographs downloaded from https://media.vibefather.ai/assets/32f98950-18fb-4e52-8b67-53d669c12f72/. Precision industrial hardware palette: obsidian anodized slate (#111317), milled graphite surface (#1B1E24), warm PBT ivory (#F2EDE2), bead-blasted brass (#C4A46C), and terracotta Esc accent (#C85032). Sections: (1) Precision Sticky Top Bar with geometric 65% layout emblem + [BRAND], jump links (#acoustic-lab, #engineering, #configurator, #foundry), Web Audio Sound Mute/Unmute indicator, and live Build Bag button; (2) Full-Bleed Studio Desk Hero above the fold at 1440x900 using kb-hero-anodized-desk.webp (CNC keyboard + coiled cable on right walnut desk, dark plaster negative space on left holding crisp Space Grotesk display title '[MODEL_NAME] — [HERO_TAGLINE]', machined spec pills '6063 CNC · 1.84kg · 6.5deg', 'Configure Your Build' terracotta CTA, and 'Test Switch Acoustics' ghost CTA); (3) Interactive Web Audio Acoustic Switch Sound Lab (#acoustic-lab): paired with kb-switches-tray-macro.webp — interactive 15-key tactile mini-board supporting BOTH mouse clicks AND real typing, letting visitors switch between 3 synthesized acoustic profiles (Cream Linear 45g · Crisp Clack, Smoky Tactile 62g · Rounded Bump, Obsidian POM 55g · Deep Thock) + Switch Plate (Brass / Polycarbonate / FR4) altering Web Audio resonant filter frequency & decay live (zero external audio files, audio starts strictly on user gesture with clear Mute button) + live SVG acoustic frequency spectrum bar; (4) Acoustic Weight & Exploded Gasket Architecture (#engineering): asymmetric editorial gallery showcasing kb-brass-weight-bottom.webp and kb-gasket-exploded-flatlay.webp with clickable layer specs (CNC Top Case, Poron Gasket Strip, Sandblasted Brass Plate, 1.6mm Hot-Swap PCB, 620g Internal Brass Weight); (5) Live Custom Build Configurator (#configurator): pick Case Anodization (Slate Silver / Obsidian Black / Warm Champagne), Plate Material (Brushed Brass / Matte FR4 / Frosted Polycarb), Switch Pack (70x Linear / Tactile / Silent), and Blank PBT Keycap Kit — updating live build weight (g), acoustic firmness rating, price ($), and one-click 'Add Custom Kit to Bag' persisted in localStorage; (6) Batch Foundry Status Tracker & Slide-Over Build Bag Drawer (#foundry): transparent 4-stage batch progress bar (CNC Milling -> Bead Blast & Anodize -> QC Inspection -> Worldwide Dispatch, zero calendar years) + working Build Bag cart drawer + minimal footer ([CONTACT_EMAIL]).

- Audience: Mechanical keyboard enthusiasts, industrial hardware makers, developer toolmakers, and boutique CNC accessory brands.
- Goal: Deliver an iconic, tactile hardware flagship where studio CNC photography pairs seamlessly with a playable Web Audio switch-sound tester and live custom build configurator.
- Tone: Machined, tactile, enthusiast-authentic, understated precision — bespoke acoustic craft.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Download all 4 studio photographs from https://media.vibefather.ai/assets/32f98950-18fb-4e52-8b67-53d669c12f72/ into public/images/ and reference via ./images/*.webp — never hotlink.
  - Implement src/lib/switchSynth.ts synthesizing realistic mechanical switch bottom-out and upstroke sounds via native Web Audio API (filtered noise bursts + woody resonant bandpass filters varying by switch + plate), started only on user gesture with visible Mute toggle.
  - Centralize switch profiles, exploded gasket layers, configurator options, and batch foundry metrics in src/content.ts; persist Build Bag in localStorage.

## Variables
- [BRAND] — Keyboard atelier name (default: "Taktil Works"). Fictional CNC mechanical keyboard studio name
- [MODEL_NAME] — Flagship 65% board name (default: "Kerno-65"). Fictional flagship keyboard model
- [HERO_TAGLINE] — Hero concise tagline (default: "Acoustic brass weight, zero-flex isolation."). 5-7 word hardware positioning line
- [CITY_STUDIO] — Machining studio city (default: "Stuttgart · Small-Batch Foundry"). Studio origin label
- [CONTACT_EMAIL] — Atelier support email (default: "foundry@taktilworks.example"). Fictional studio email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/custom-mechanical-keyboard-atelier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/custom-mechanical-keyboard-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/custom-mechanical-keyboard-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
