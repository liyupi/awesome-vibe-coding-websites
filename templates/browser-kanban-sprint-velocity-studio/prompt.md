# Kanban Sprint Velocity Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
[BRAND] is an ultra-fast, zero-backend, keyboard-first engineering sprint Kanban board and live velocity analytics studio built for [TEAM_NAME] running [CYCLE_LABEL]. Opening immediately into a viewport-locked obsidian frosted-glass cockpit pre-loaded with 14 realistic fictional engineering issues prefixed with [ISSUE_PREFIX], it pairs four smooth drag-and-drop columns (Backlog, In Progress, Review, Shipped), editable per-column WIP limit guardrails, an instant Cmd+K quick-create and status command palette, assignee and priority filter chips, a slide-over issue inspector, live interactive SVG Sprint Burndown and Cycle-Time scatter charts that recalculate immediately as cards move, CSV/JSON/Markdown sprint summary exports, and full localStorage persistence.

- Audience: Engineering leads, staff developers, technical founders, and high-velocity software squads who want a tactile keyboard-driven Kanban workspace paired with immediate burndown and cycle-time feedback.
- Goal: Let any visitor manipulate a realistic live engineering sprint immediately—dragging or keyboard-moving cards across columns, tripping WIP guardrails, watching burndown and cycle-time scatter charts update in real time, opening the Cmd+K command palette, and exporting a structured sprint summary in one click.
- Tone: Focused, razor-sharp, engineered, and quiet—combining obsidian dark-glass restraint with luminous electric cyan and violet telemetry accents and zero marketing clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so the static bundle runs cleanly under any hosted subpath with zero source maps.
  - Import @fontsource/inter (400, 500, 600, 700), @fontsource/space-grotesk (500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) directly in src/main.tsx—zero external font links.
  - Lock the full application shell strictly to the viewport on desktop and mobile (html, body, #root { height: 100dvh; overflow: hidden; }) using a crisp 3-row CSS grid (52px top command bar, minmax(0, 1fr) workspace, 30px bottom status/shortcut strip) with min-height: 0 and internal column scrolling so document.documentElement.scrollHeight never exceeds the viewport height and zero blank backdrop ever appears below the shell.
  - Centralize all default brand tokens, two switchable fictional sprint cycles (Cycle 14 and Cycle 15), 14+ fictional engineering tickets, fictional teammate roster, subsystem labels, and initial WIP limits inside a single src/content.ts module.
  - Persist full workspace state (cycles, issues, column ordering, WIP limits, active filters, analytics collapsed state) to localStorage under a key derived from the brand slug, with safe schema validation fallback and one-click Reset Workspace.
  - Implement global keyboard handlers (Cmd/Ctrl+K for Command Palette, C for Quick New Issue, J/K for card selection, H/L for moving selected card across columns, Enter for Issue Inspector, Escape to close modals/drawers, ? for Shortcut Guide) while safely ignoring keystrokes when an input, textarea, or select is focused.

## Variables
- [BRAND] — Workspace brand name (default: "VelocityBoard"). Shown in the top navigation bar, page title, export filenames, and optional footer credit strip.
- [TEAM_NAME] — Engineering team name (default: "Core Runtime Eng"). Displayed in the workspace switcher badge and exported sprint summaries.
- [CYCLE_LABEL] — Active sprint cycle title (default: "Cycle 14 · Edge Kernel"). Active sprint cycle label using relative cycle numbers only—never calendar dates or years.
- [ISSUE_PREFIX] — Ticket ID prefix (default: "VB"). Two-to-four uppercase letters used for ticket identifiers such as VB-101, VB-102.
- [ACCENT_COLOR] — Primary luminous telemetry accent hex (default: "#22D3EE"). Electric cyan glow used for active focus rings, live burndown curve, and active pills.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/kanban-sprint-velocity-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/browser-kanban-sprint-velocity-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/browser-kanban-sprint-velocity-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
