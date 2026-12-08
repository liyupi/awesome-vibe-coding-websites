# Blog CMS Admin Panel

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A refined editorial headless Blog CMS administration console featuring a filterable Post Library, Split-Pane Markdown Authoring Studio with formatting toolbar and live Reader Preview, real-time SEO & OpenGraph Card Inspector, Scheduled Queue, Tag/Author directory, and YAML-frontmatter Markdown export persisted in localStorage.

- Audience: Technical editors, founder-writers, developer-relations teams, and indie digital publications managing multi-author Markdown blogs.
- Goal: Offer an immediately joyful, calm writing and publishing control room where creating, formatting, optimizing SEO, and publishing articles feels effortless.
- Tone: Calm literary editorial precision—warm paper surfaces, restrained ink hierarchy, and zero bloated enterprise CMS clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist`. No backend, no server code, no external APIs.
- Setup:
  - npm install

## Variables
- [BRAND] — CMS / publication name (default: "FolioPress"). Invented editorial blog CMS brand
- [PUBLICATION_DOMAIN] — Live blog domain (default: "foliopress.journal"). Domain previewed in SEO SERP & slug inspector
- [CHIEF_EDITOR] — Default editor name (default: "Clara Novak"). Invented managing editor account
- [PRIMARY_TOPIC] — Editorial focus (default: "Product Design & Architecture"). Core subject focus of starter blog articles
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/blog-cms-admin-panel in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/blog-cms-admin-panel?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/blog-cms-admin-panel · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
