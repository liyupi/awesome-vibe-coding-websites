---
name: "Animated Git Branch Merge Motion"
rounded: "full"
colors:
  deep_terminal_obsidian: "#070B12"
  graph_chamber_slate: "#0D131F"
  telemetry_well_charcoal: "#090E18"
  technical_grid_hairline: "#1D293D"
  main_trunk_cyan: "#38BDF8"
  feature_branch_violet: "#A78BFA"
  hotfix_branch_amber: "#FBBF24"
  ci_emerald_deployed: "#34D399"
  terminal_crisp_white: "#F8FAFC"
  muted_commit_slate: "#8B9BB4"
typography:
  repository_stage_title_release_tag_hero_pill: { family: "Space Grotesk", weights: [600, 700] }
  controls_popover_labels_workflow_presets_badges: { family: "Inter", weights: [400, 500, 600] }
  branch_refs_commit_shas_ci_check_pills_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh deep terminal obsidian (#070B12) stage with zero page scroll and zero permanent headers/sidebars/footers. On 1440x900 desktop, the floating terminal commit-graph frame sits dead-center occupying ~86% width x ~78% height with generous breathing room around the three horizontal Bezier branch tracks (upper feat rail, central main trunk, lower fix rail) and right-hand release node; on 9:16 and 390x844 portrait mobile, the canvas cleanly switches to a bespoke vertical commit-DAG orientation (flowing top-to-bottom with 3 parallel vertical branch lanes converging cleanly into the bottom release burst card and crisp >= 12px branch/CI badges, reserving >= 72px bottom clearance above the compact floating capsule). Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall)."
radius: "20px precision corners on the floating terminal commit-graph frame (16px on mobile); 999px full-pill corners on branch ref tags ('main', [FEATURE_BRANCH], [HOTFIX_BRANCH]), CI status pills ('checks 12/12'), the '[RELEASE_TAG]' burst badge, and the bottom-right floating capsule; 16px on the Controls/Export popover; 10px on palette swatches, inputs, and code tabs."
---

# Animated Git Branch Merge Motion — Design System

## Overview
A pure-stage, zero-chrome full-bleed deep terminal obsidian (#070B12) 60fps deterministic developer workflow motion block animating a glowing multi-branch Git commit graph (main, [FEATURE_BRANCH], [HOTFIX_BRANCH]) merging into production with a radiant release burst ([RELEASE_TAG]). At t = 0.00s, the entire focal commit DAG is ALREADY cleanly framed, legible, and glowing—displaying the floating repo workspace card ([BRAND]), 3 distinct glowing Bezier branch rails, 8 crisp commit nodes with short SHAs and concise fictional commit subjects, active luminous pulse packets gliding along the rails, and live CI status badges already visible—so frame 0 is immediately arresting and balanced. Across a seamless 8.0-second deterministic loop exposed via window.__vfSeek(t), CI badges flip crisply to emerald green ('checks 12/12'), both side branches sweep gracefully into main along cubic Bezier merge rails, and a luminous emerald-cyan radial shockwave locks in the '[RELEASE_TAG]' badge ('v3.4.0 · Deployed') before smoothly cycling back to t = 0.00s. On initial load, only the live 60fps Git graph stage occupying >= 82% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Developer-tool founders, DevRel engineers, infrastructure teams, open-source maintainers, and technical product marketers producing sleek CI/CD launch loops, changelog animations, and hero visuals.
- Tone: Terminal-precision, crisp engineering telemetry, luminous obsidian-dark minimalism — razor-sharp vector Bezier rails and monospace SHAs lit with vibrant cyan, ultraviolet, amber, and emerald deploy glow.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Terminal Obsidian** `#070B12` — Full-bleed 100dvh studio canvas backdrop surrounding the commit graph stage
- **Graph Chamber Slate** `#0D131F` — Floating frosted terminal graph container surface with subtle top specular sheen
- **Telemetry Well Charcoal** `#090E18` — Inner recessed CI check bar, commit badge pill wells, and Code Drawer background
- **Technical Grid Hairline** `#1D293D` — Crisp 1px borders framing the terminal chamber, subtle dot-grid coordinates, and inactive track rails
- **Main Trunk Cyan** `#38BDF8` — Primary main branch rail, commit node rings, active data pulse cores, and Controls active accent
- **Feature Branch Violet** `#A78BFA` — Upper [FEATURE_BRANCH] cubic Bezier rail, commit nodes, and traveling packet trail glow
- **Hotfix Branch Amber** `#FBBF24` — Lower [HOTFIX_BRANCH] cubic Bezier rail, in-progress CI spinner accent before flipping green
- **CI Emerald Deployed** `#34D399` — Green 'checks 12/12' pass badges, merge commit verification ring, and radiant '[RELEASE_TAG]' burst
- **Terminal Crisp White** `#F8FAFC` — Primary repository title, active commit hashes, release badge typography, and crisp pulse cores
- **Muted Commit Slate** `#8B9BB4` — Commit short SHAs, concise commit descriptions, pipeline latency telemetry, and secondary labels

## Typography
- **Repository Stage Title & Release Tag Hero Pill** — Space Grotesk (OFL), weights 600/700. Self-host the font files.
- **Controls Popover Labels, Workflow Presets & Badges** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Branch Refs, Commit SHAs, CI Check Pills & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh deep terminal obsidian (#070B12) stage with zero page scroll and zero permanent headers/sidebars/footers. On 1440x900 desktop, the floating terminal commit-graph frame sits dead-center occupying ~86% width x ~78% height with generous breathing room around the three horizontal Bezier branch tracks (upper feat rail, central main trunk, lower fix rail) and right-hand release node; on 9:16 and 390x844 portrait mobile, the canvas cleanly switches to a bespoke vertical commit-DAG orientation (flowing top-to-bottom with 3 parallel vertical branch lanes converging cleanly into the bottom release burst card and crisp >= 12px branch/CI badges, reserving >= 72px bottom clearance above the compact floating capsule). Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D developer commit-graph visualization on deep terminal obsidian (#070B12): subtle technical dot-matrix coordinate grid, frosted dark terminal viewport shell with 1px specular border, luminous layered cubic Bezier branch tracks with radial additive glow trails, machined glowing commit circles with inner rings, live CI verification pills, crisp monospace SHA tags, and a multi-ring emerald-cyan radial release burst with fine particle sparks. Zero external photos, bitmaps, or third-party logos.

## Shapes
- Border radius: 20px precision corners on the floating terminal commit-graph frame (16px on mobile); 999px full-pill corners on branch ref tags ('main', [FEATURE_BRANCH], [HOTFIX_BRANCH]), CI status pills ('checks 12/12'), the '[RELEASE_TAG]' burst badge, and the bottom-right floating capsule; 16px on the Controls/Export popover; 10px on palette swatches, inputs, and code tabs. (token: `full`)

## Components
- Full-Bleed Terminal Obsidian 60fps Git Merge Graph Stage (Fixed 100vw x 100dvh deep terminal obsidian (#070B12) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 82% focal dominance across 1440x900 desktop (horizontal DAG) and 390x844 portrait mobile (bespoke vertical DAG with >= 12px labels and >= 72px bottom clearance above the capsule) with zero scroll.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and compact icon-only layout on 390x844 mobile with zero horizontal overflow.)
- On-Demand Graph Presets, Scrubber & Export Popover (Fixed bottom-16 right-4 z-40 frosted terminal panel (bg-[#0D131F]/96 backdrop-blur-2xl border border-[#1D293D] rounded-2xl p-4 shadow-2xl) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#090E18]/96 backdrop-blur-2xl border-l border-[#1D293D] with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed deep terminal obsidian (#070B12) 100dvh stage must center the Git branch merge graph at >= 82% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER open on an empty dark terminal or blank graph during t = 0.00s–0.80s: at t = 0.00s, the complete multi-branch DAG (main, [FEATURE_BRANCH], [HOTFIX_BRANCH]), commit nodes, glowing pulse packets, and live CI check pills MUST already be vividly rendered and balanced.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never use real Git hosting platforms, brand names, mascots, or trademarked developer products (no GitHub, GitLab, Bitbucket, Vercel, Linear, Netlify, AWS, Docker, Stripe), and never display any calendar dates or years anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee zero console errors, clean vertical DAG layout on 390x844 mobile with >= 12px labels and >= 72px bottom clearance above the compact capsule, and zero horizontal overflow.

## Motion
- Pure deterministic 60fps seamless 8.0-second cycle (480 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderGitMergeFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t) so every Bezier rail arc, traveling pulse packet coordinate, CI check flip, merge junction halo, and release burst ring is 100% pixel-reproducible.
- CRITICAL FRAME-0 PRESENCE (0.00s–0.80s): NEVER open on an empty dark terminal! At t = 0.00s, the complete multi-branch Git DAG is ALREADY brightly framed at 100% crispness—showing the repository header pill ('[BRAND] · pipeline/main'), all three luminous Bezier tracks ('main' in #38BDF8, '[FEATURE_BRANCH]' in #A78BFA, '[HOTFIX_BRANCH]' in #FBBF24), 8 styled commit nodes with short SHAs ('a4f9c2', 'b81e04', 'e32a7d') and crisp fictional labels ('cache edge kv', 'harden jwt ttl'), live glowing pulse packets already streaking midway along the Bezier curves with luminous comet tails, and live CI check badges ('checks 10/12' actively climbing toward '12/12').
- CI Verification Lock-In (0.80s–2.50s): Glowing energy packets stream smoothly along both feature and hotfix cubic Bezier tracks; as packets pass each branch's CI checkpoint node, status pills snap from spinning amber into glowing CI Emerald Deployed (#34D399) with crisp checkmarks and tabular counter lock ('checks 12/12 · 0.8s'), accompanied by subtle soft-glow ring ripples.
- Graceful Bezier Branch Merge & Release Tag Burst (2.50s–5.60s): The violet [FEATURE_BRANCH] spline smoothly illuminates its convergence curve into main at t = 2.75s followed swiftly by the amber [HOTFIX_BRANCH] convergence curve at t = 3.55s; dual emerald-cyan merge commit rings pulse brightly on main, sending an accelerated high-luminance deploy packet to the terminal release node at t = 4.25s where a multi-ring radial shockwave and fine telemetry spark burst expand smoothly around the glowing '[RELEASE_TAG]' pill ('v3.4.0 · Deployed').
- Hold & Seamless Loop Reset (5.60s–8.00s): The deployed state gleams cleanly from 5.60s–6.75s with gentle specular rim breathing across the merged main trunk; from 6.75s–8.00s a sleek horizontal scan sweep refreshes the active branch pulse packets and smoothly transitions back to the exact populated opening state at t = 0.00s with zero blank frame. Under prefers-reduced-motion: reduce, pause deterministically at the iconic post-merge celebration frame (t = 4.80s) with all branches merged, 'checks 12/12' emerald green, and '[RELEASE_TAG]' glowing while scrubbing, presets, and exports remain fully interactive.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D developer commit-graph visualization on deep terminal obsidian (#070B12): subtle technical dot-matrix coordinate grid, frosted dark terminal viewport shell with 1px specular border, luminous layered cubic Bezier branch tracks with radial additive glow trails, machined glowing commit circles with inner rings, live CI verification pills, crisp monospace SHA tags, and a multi-ring emerald-cyan radial release burst with fine particle sparks. Zero external photos, bitmaps, or third-party logos.

## Tone
Terminal-precision, crisp engineering telemetry, luminous obsidian-dark minimalism — razor-sharp vector Bezier rails and monospace SHAs lit with vibrant cyan, ultraviolet, amber, and emerald deploy glow.

---
— Prompt by VibeFather · https://vibefather.ai/t/animated-git-branch-merge-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
