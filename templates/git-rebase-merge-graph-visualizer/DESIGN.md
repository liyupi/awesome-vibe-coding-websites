---
name: "Git Rebase Merge Graph Visualizer"
colors:
  swiss_paper_stone: "#F6F5F1"
  graph_sheet_white: "#FFFFFF"
  graphite_ink: "#12151A"
  main_branch_cobalt: "#1D4ED8"
  feature_branch_amber: "#C96A1B"
  hotfix_head_emerald: "#0F766E"
typography:
  console_title_scenario_tabs_inspector_headers: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  operation_explanations_challenge_goals_helper_copy: { family: "Inter", weights: [400, 500, 600] }
  short_sha_1_hashes_a4f8c2_branch_refs_git_rebase_main_cli_reflog_entries: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Crisp 12-column Swiss workbench (top scenario bar + 8-col live SVG Commit DAG Canvas + 4-col Command Deck & Reflog Drawer + bottom CLI bar) fitting cleanly at 1440x900; tidy vertical stack on 390x844 mobile."
radius: "Architectural 4px–6px panels, circular SVG commit nodes, and crisp pill ref tags."
---

# Git Rebase Merge Graph Visualizer — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Swiss Paper Stone** `#F6F5F1` — Clean daylight developer workbench backdrop
- **Graph Sheet White** `#FFFFFF` — Commit DAG stage, CLI bar, and Reflog/Inspector panels
- **Graphite Ink** `#12151A` — Headings, commit messages, and crisp Swiss rules
- **Main Branch Cobalt** `#1D4ED8` — Primary `main` rail, commit nodes, and primary action buttons
- **Feature Branch Amber** `#C96A1B` — Feature branch rail, rebased node highlights, and squash tags
- **Hotfix / HEAD Emerald** `#0F766E` — Active `HEAD` badge, cherry-picked commits, and reflog recovery CTA

## Typography
- **Console title, scenario tabs & inspector headers** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Operation explanations, challenge goals & helper copy** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Short SHA-1 hashes (`a4f8c2`), branch refs, `git rebase main` CLI & reflog entries** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Spacing & shape
- Spacing: Crisp 12-column Swiss workbench (top scenario bar + 8-col live SVG Commit DAG Canvas + 4-col Command Deck & Reflog Drawer + bottom CLI bar) fitting cleanly at 1440x900; tidy vertical stack on 390x844 mobile.
- Radius: Architectural 4px–6px panels, circular SVG commit nodes, and crisp pill ref tags.

## Motion
- Smooth SVG commit-node entrance and dashed ghost-link tracing whenever `rebase` replays feature commits onto a new base
- Instant `HEAD` pointer glide between branches on checkout, merge, or reflog undo

## Imagery
100% deterministic SVG commit DAG graph, Bezier branch tracks, and monospace terminal rails (zero external images).

## Tone
Daylight Swiss developer workbench — warm paper stone canvas, crisp 1px borders, color-coded branch tracks (`cobalt main`, `amber feature`, `emerald hotfix`), and monospace SHA badges.

---
— Prompt by VibeFather · https://vibefather.ai/t/git-rebase-merge-graph-visualizer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
