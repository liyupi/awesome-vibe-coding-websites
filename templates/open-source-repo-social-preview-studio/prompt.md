# Open Source Repo Social Preview Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A fast, zero-backend Open Graph 1280x640 repository banner studio called [BRAND], pre-populated with a crisp social preview card for `[REPO_OWNER]/[REPO_NAME]` ('[REPO_TAGLINE]', `$ [INSTALL_CMD]`). Lets maintainers switch 6 distinctive developer aesthetics, customize metadata pills and geometric vector emblems, inspect a live chat/social unfurl mockup, and export retina 2x (2560x1280) PNGs purely in the browser via HTML5 Canvas.

- Audience: Open-source maintainers, library authors, indie hackers, and DevRel teams shipping launch announcements and repository social previews.
- Goal: Generate crisp, unmistakable 1280x640 Open Graph banners in 30 seconds completely offline without wrestling with headless screenshot servers.
- Tone: Developer craft precision — crisp typography, generous breathing room, instant retina export.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html always emits relative ./assets/... paths
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx so HTML5 Canvas text export uses local bundled fonts without tainting
  - Implement a dedicated pure HTML5 2D Canvas exporter in src/canvasExporter.ts that faithfully renders all 6 visual themes, background dot/grid/scanline patterns, 8 geometric emblems, wrapped tagline, CLI command pill, and stat badges at exact 2560x1280 (2x Retina) or 1280x640 (1x OG) resolution and downloads a real .png via canvas.toBlob()
  - Keep starter repo settings, 6 visual theme tokens, and 8 geometric SVG emblem paths in src/content.ts keyed off [BRAND], [REPO_OWNER], [REPO_NAME], [REPO_TAGLINE], and [INSTALL_CMD], saving drafts to localStorage

## Variables
- [BRAND] — Studio tool name (default: "RepoCard"). Invented Open Graph studio name
- [REPO_OWNER] — Repository org/owner slug (default: "vektor-oss"). Shown before slash
- [REPO_NAME] — Repository package name (default: "stream-kv"). Main display repo name
- [REPO_TAGLINE] — Concise 1-line project description (default: "Embedded transactional key-value store with zero-allocation snapshots in pure TypeScript."). Displayed beneath repo title
- [INSTALL_CMD] — Package install snippet (default: "npm i @vektor/stream-kv"). Displayed in bottom CLI badge
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/open-source-repo-social-preview-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/open-source-repo-social-preview-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/open-source-repo-social-preview-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
