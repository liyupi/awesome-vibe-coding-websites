# Noir Detective Cinema Showcase

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A stark monochrome silver-halide classic film noir and screenplay archive website for [BRAND] at [ARCHIVE_DISTRICT]. Engineered around deep velvet black (#060607), crisp silver-white (#F4F4F5), and a solitary crimson danger accent (#DC2626), the showcase unites dramatic diagonal Venetian-blind light beams rendered dynamically via HTML5 Canvas and CSS lighting layers, an interactive scene spotlight-angle slider, a live film-grain intensity toggle, moody Web Audio API upright jazz-bass note accents (with a clear header mute toggle), typewriter monospace detective case dossiers with evidence tabs and redaction reveals, an annotated screenplay reader, and a 35mm reel screening roster.

- Audience: Independent filmmakers, screenwriters, cinema archivists, editorial art directors, and creative developers looking for uncompromising high-contrast monochrome film-noir atmosphere.
- Goal: Deliver unforgettable silver-halide chiaroscuro tension where light angle, grain texture, typewriter storytelling, and understated upright-bass audio respond tangibly to every visitor interaction.
- Tone: Taut, atmospheric, razor-edged, and literary—evoking rain-slicked piers, carbon-copy police dossiers, and 35mm nitrate prints, with strictly zero calendar years or real movie references.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/oswald (OFL-1.1), @fontsource/courier-prime (OFL-1.1), @fontsource/libre-franklin (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false }, and both @tailwindcss/vite and @vitejs/plugin-react.
  - Import @fontsource/oswald (500, 600, 700), @fontsource/courier-prime (400, 700), and @fontsource/libre-franklin (400, 500, 600) directly in src/main.tsx so all typography is self-hosted in dist/ with zero external CDN requests.
  - Define reusable film-noir chiaroscuro CSS layers in src/index.css: dynamic diagonal Venetian-blind shadow beam overlay driven by CSS custom property (--beam-angle), 35mm sprocket-hole border strips, subtle SVG/CSS silver-halide film-grain intensity presets (off, silver-400, heavy-1600), and crisp redacted-text toggle styling.
  - Build src/lib/noirBassAudio.ts using purely the Web Audio API (zero external audio files): synthesize moody, resonant plucked upright double-bass jazz notes (warm low-pass filtered triangle + muted sine sub-harmonic with finger-pluck transient and subtle smoky hall decay) plus an optional dry mechanical typewriter carriage click; start strictly after first user gesture and bind cleanly to the top-bar Jazz Bass Mute/Live toggle.
  - Centralize all case dossiers, evidence schematics, screenplay scenes, 35mm reel listings, and chiaroscuro tokens in src/content.ts, persisting film-grain mode, spotlight angle, revealed redactions, and saved watchlist reels in localStorage.

## Variables
- [BRAND] — Fictional film noir archive and cinema showcase name (default: "Shadowline Film Archive"). Fictional monochrome cinema vault or detective film collective name.
- [TAGLINE] — Hero noir manifesto sentence (default: "Stark silver-halide prints, diagonal Venetian shadows, and typewriter case files preserved for late-night screenings."). Crisp atmospheric sentence positioned below the stark Oswald display title.
- [ARCHIVE_DISTRICT] — Fictional screening room location (default: "Mercer Dock Screening Room · Reel Vault B"). Fictional harbor/downtown theater address for eyebrow and colophon.
- [PRIMARY_CTA] — Primary header and hero button text (default: "Open Case Dossiers"). Scrolls smoothly to the interactive detective case dossiers section.
- [ARCHIVE_EMAIL] — Fictional cinema archive contact email (default: "vault@shadowline-archive.example"). Use a fictional .example domain.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/noir-detective-cinema-showcase in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/noir-detective-cinema-showcase?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/noir-detective-cinema-showcase · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
