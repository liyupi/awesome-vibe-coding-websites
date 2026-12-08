# Git Rebase Merge Graph Visualizer

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A daylight Swiss interactive Git commit DAG and rebase/merge visualizer ([BRAND], repo '[DEFAULT_REPO]', active branch '[DEFAULT_BRANCH]'). Runs a real immutable commit graph engine supporting commit, branch, merge, rebase (with ghosted pre-rebase commits and fresh SHAs), cherry-pick, squash, reset, and one-click Reflog recovery.

- Audience: Software engineers, team leads, computer-science educators, and developers mastering rebase, cherry-pick, and reflog recovery.
- Goal: Make invisible Git pointer rewiring — especially how rebase creates brand-new commit SHAs while leaving originals recoverable in reflog — unmistakably clear in 10 seconds.
- Tone: Daylight Swiss developer workbench — warm paper stone canvas, crisp 1px borders, color-coded branch tracks (`cobalt main`, `amber feature`, `emerald hotfix`), and monospace SHA badges.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build a genuine deterministic in-memory Git DAG engine (`src/lib/gitDagEngine.ts`) tracking commits (`id`, `parents[]`, `message`, `branchOrigin`, `rebasedFrom?`, `orphaned?`), branch refs, `HEAD` (attached or detached), and full `reflog[]` snapshots supporting one-click Reflog Restore plus both tactile action buttons AND a real mini CLI parser (`git commit -m`, `git checkout -b`, `git merge`, `git rebase`, `git cherry-pick`, `git reset --hard`).
  - Render the commit DAG on a crisp responsive horizontal/vertical SVG graph with curved Bezier branch rails, dashed translucent ghost nodes for pre-rebase/orphaned commits (toggleable `Show Orphaned`), animated `HEAD -> branch` pill labels, and clickable commit inspection.

## Variables
- [BRAND] — Git graph visualizer name (default: "GraphGit"). Invented developer education workbench
- [DEFAULT_REPO] — Default sample repository name (default: "edge-router-core"). Shown in top console header
- [DEFAULT_BRANCH] — Default feature branch label (default: "feat/auth-tokens"). Pre-seeded diverged branch ready to rebase or merge
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/git-rebase-merge-graph-visualizer in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/git-rebase-merge-graph-visualizer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/git-rebase-merge-graph-visualizer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
