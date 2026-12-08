# Cloud Drive File Manager

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A crisp, full-featured cloud storage & file manager workspace for [BRAND] ([WORKSPACE_NAME]), seeded with rich realistic files and folders for a fictional creative studio (never empty on load). Clean precision-utility palette: cool workspace mist (#F7F8FA), crisp pure white surfaces (#FFFFFF), carbon ink (#12151C), action cobalt (#2563EB), folder amber (#D97706), and hairline borders (#E2E6ED). Layout: (1) Left Collapsible Navigation & Nested Folder Tree Sidebar (256px desktop, slide drawer on 390px mobile): geometric folder-cloud emblem + [BRAND], '+ Upload File' primary button (opens real file picker + accepts drag-and-drop onto the file canvas), '+ New Folder' action, Views (All Files, Recent, Starred, Shared with Team, Trash with item count), expandable Nested Folder Tree (Brand Systems -> Typography / Campaigns, Client Decks, Product Specs, Contracts), and Live Storage Quota Bar (`64.2 GB / 100 GB · Design, Docs, Media` segmented bar); (2) Sticky Top Command Bar: clickable Folder Breadcrumbs (`Workspace / Brand Systems / Campaigns`), instant filename search input, File-Type filter chips (All / Docs / Design / Sheets / Decks), Sort dropdown (Name / Modified / Size), and Grid vs List view switcher; (3) Main File Browser Canvas: displays folders and rich file cards with crisp code-drawn miniature previews (vector wireframe cards, typography sheets, markdown docs, chart slides), hover action triggers (Star, Share, Rename, Move, Delete), multi-file drag-and-drop upload overlay zone, and Trash Restore / Empty Trash controls; (4) Right-Hand Instant File Preview & Inspector Drawer (360px): clicking any file immediately displays an enlarged crisp live preview (rendered Markdown/text content, SVG visual layout card, or uploaded local image preview), metadata (Size, Folder path, Modified relative time without calendar years, Owner), inline Rename input, Move Folder selector, and 'Share Link' dialog button (Private / Anyone with Link · Viewer / Editor role selector + Copy Link confirmation); (5) All uploaded files, new folders, renames, moves, stars, share settings, and trash items persist cleanly in localStorage.

- Audience: SaaS product teams, creative agencies, enterprise portals, and indie builders crafting modern cloud storage and digital asset management interfaces.
- Goal: Deliver an unmistakably polished, fast, genuinely usable cloud file manager where nested folders, drag-and-drop uploads, instant previews, sharing permissions, and trash restore work end-to-end offline.
- Tone: Clean, crisp, fast, dependable — precision cloud workstation clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Centralize the seeded creative agency folder tree, 16 rich sample files (with preview content/SVG specs), and team collaborators in src/content.ts; persist all file mutations, local drag-drop uploads, stars, and trash in localStorage.

## Variables
- [BRAND] — Cloud drive product name (default: "VaultDesk"). Fictional cloud storage workspace name
- [WORKSPACE_NAME] — Default team workspace (default: "Atelier Koma Studio"). Fictional creative agency workspace name
- [USER_NAME] — Default signed-in user (default: "Clara Berg"). Fictional creative director name
- [STORAGE_LIMIT_GB] — Workspace storage quota (default: "100 GB"). Storage plan cap shown in sidebar
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/cloud-drive-file-manager in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/cloud-drive-file-manager?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/cloud-drive-file-manager · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
