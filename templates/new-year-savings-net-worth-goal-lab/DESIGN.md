---
name: "New Year Savings Net-Worth Goal Lab"
rounded: "full"
colors:
  frosted_daylight_canvas: "#F4F7FA"
  luminous_frosted_surface: "#FFFFFF"
  ice_mist_well: "#EAF0F6"
  deep_slate_ink: "#0F172A"
  cool_graphite: "#475569"
  glacial_hairline: "#DCE5F0"
  emerald_yield: "#059669"
  luminous_cyan: "#0891B2"
  ocean_cobalt: "#2563EB"
  warm_amber_vault: "#D97706"
  royal_indigo_glow: "#4F46E5"
typography:
  brand_wordmark_section_headlines_and_hero_goal_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  controls_jar_labels_tooltips_and_concise_financial_explanations: { family: "Inter", weights: [400, 500, 600, 700] }
  currency_odometers_weekly_tile_amounts_apy_sliders_and_chart_ticks: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Max workspace container 1360px centered with 16px mobile / 32px desktop side gutters, tight 16px-20px hero spacing so the live net-worth odometer strip and full 52-week interactive ladder sit prominently above the fold on 1440x900 desktop, followed by 28px-36px rhythmic gaps between the 4 Glass Goal Jars, Compound Curve + Allocation Split, and Offline Export Bar."
radius: "Precision frosted-glass geometry: 14px on primary frosted surface cards, 10px on interactive weekly savings tiles and glass jar cards, 8px on compact quick-deposit buttons and inputs, and 999px strictly on filter pills, currency switchers, and yield badges."
---

# New Year Savings Net-Worth Goal Lab — Design System

## Overview
Build an evergreen, frosted-daylight New Year savings challenge and personal net-worth accelerator web application for [BRAND], pre-configured for [OWNER_NAME]'s [SPRINT_NAME] toward [ANNUAL_GOAL] with core investment jar [PRIMARY_JAR]. Open immediately onto a luminous wealth workspace with realistic pre-populated balances and zero empty states: a live tabular-nums net-worth and progress odometer strip, an interactive 52-week progressive savings ladder (W01-W52) with tap-to-complete tiles and scale presets, four visual translucent SVG savings goal jars (Emergency Reserve, Global Travel, [PRIMARY_JAR], Home Downpayment) featuring smooth animated liquid wave fill levels and quick-deposit controls, an interactive SVG compound-growth curve slider comparing baseline versus accelerated monthly savings rates over evergreen horizons (+5Y, +10Y, +15Y, +20Y), and a live interactive SVG asset allocation donut chart with target-drift diagnostics. Include subtle procedural Web Audio tactile chimes with a persistent header mute toggle, automatic localStorage persistence for all mutations, offline HTML5 Canvas 2x PNG wealth snapshot export, and one-click JSON and CSV ledger export plus JSON restore. Centralize all copy, starting jar balances, ladder presets, currency formatting options, and target weights in one clean src/content.ts file. Never print any hardcoded four-digit calendar year or fixed calendar date strings anywhere.

- Audience: Salaried professionals, indie hackers, freelancers, and detail-oriented personal finance planners seeking a crisp, motivating local-first web studio to run a 52-week savings challenge and model long-term compound wealth.
- Tone: Luminous, Swiss-fintech precise, encouraging, and serene—crystal-clear numbers on frosted daylight glass with understated oceanic emerald and cobalt accents, free of casino-style hype.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Frosted Daylight Canvas** `#F4F7FA` — Primary crisp daylight studio ground overlaid with subtle radial glacial cyan and emerald mesh glows
- **Luminous Frosted Surface** `#FFFFFF` — Translucent glass cards, jar stage containers, interactive chart panels, and popover drawers
- **Ice Mist Well** `#EAF0F6` — Recessed uncompleted weekly tiles, slider tracks, glass jar interior backplates, and control pills
- **Deep Slate Ink** `#0F172A` — Primary tabular numerals, Space Grotesk headings, progress odometer digits, and high-contrast buttons
- **Cool Graphite** `#475569` — Body copy, formula annotations, axis labels (+1Y to +20Y, W01-W52), and WCAG AA metadata
- **Glacial Hairline** `#DCE5F0` — Crisp 1px structural glass borders, chart gridlines, and ledger row dividers
- **Emerald Yield** `#059669` — Completed 52-week tiles, Emergency Reserve liquid fill, positive compound delta pills, and streak accents
- **Luminous Cyan** `#0891B2` — Global Travel jar liquid fill, accelerated compound-growth comparison curve, and interactive hover crosshair
- **Ocean Cobalt** `#2563EB` — Primary investment jar liquid fill, baseline compound trajectory stroke, and active slider thumb highlight
- **Warm Amber Vault** `#D97706` — Home Downpayment jar liquid fill, milestone progress markers, and 52-week tier badges
- **Royal Indigo Glow** `#4F46E5` — Secondary fintech mesh highlight and net-worth equity summary ring accent

## Typography
- **Brand wordmark, section headlines, and hero goal titles** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Controls, jar labels, tooltips, and concise financial explanations** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **Currency odometers, weekly tile amounts, APY sliders, and chart ticks** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Max workspace container 1360px centered with 16px mobile / 32px desktop side gutters, tight 16px-20px hero spacing so the live net-worth odometer strip and full 52-week interactive ladder sit prominently above the fold on 1440x900 desktop, followed by 28px-36px rhythmic gaps between the 4 Glass Goal Jars, Compound Curve + Allocation Split, and Offline Export Bar.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-crafted luminous fintech visual instruments: frosted-glass translucent cards over a soft CSS radial daylight mesh, four custom-drawn SVG beveled glass apothecary jars with animated clipped liquid waves and volumetric measurement ticks, interactive SVG compound-growth area curves and asset allocation donut chart, plus an offline HTML5 Canvas 2x PNG snapshot renderer—zero external stock imagery or remote CDNs.

## Shapes
- Border radius: Precision frosted-glass geometry: 14px on primary frosted surface cards, 10px on interactive weekly savings tiles and glass jar cards, 8px on compact quick-deposit buttons and inputs, and 999px strictly on filter pills, currency switchers, and yield badges. (token: `full`)

## Components
- Sticky Frosted Daylight Studio Header (Full-width sticky 64px flex bar inside a 1360px container with 16px mobile / 32px desktop side padding.)
- Live Net-Worth & 52-Week Progress Odometer Strip (4-column frosted card grid on desktop (14px gap, 16px internal padding), collapsing cleanly to a balanced 2x2 grid on 390px mobile.)
- Interactive 52-Week Progressive Savings Ladder (W01-W52) (Full-width frosted studio panel inside 1360px container; 13x4 desktop tile grid (8px gaps) adapting smoothly to 4x13 mobile touch grid.)
- Visual Translucent Savings Goal Jars with Live Liquid Fill (4-column equal-width grid on desktop (18px gaps), 2x2 grid on tablet, and single-column stack on 390px mobile.)
- Compound-Growth Curve Slider Lab & Asset Allocation Donut Split (12-column asymmetric analytical split (7 cols compound lab / 5 cols allocation donut, 20px gap), stacking cleanly to single column on tablet and 390px mobile.)
- Offline Export Studio, Ledger Actions & Evergreen Footer (Full-width frosted control bar inside 1360px container above a clean single-row 56px footer wrapping neatly on 390px mobile.)

## Do's and Don'ts
- Don't: Never display any hardcoded four-digit calendar year or specific calendar month/day date strings anywhere in the UI, chart axes, CSV export, or PNG snapshot; use strictly evergreen labels (W01-W52, Week 01-52, Q1-Q4, +1Y through +20Y, Annual Cycle, New Year Goal).
- Don't: Never reference or display any real commercial bank, brokerage, fintech, budgeting app, or card brand names, logos, or trademarks anywhere in code, copy, or sample data.
- Don't: Never load external CDN scripts, Google Fonts links, remote images, live finance APIs, or external audio files; self-host all fonts via @fontsource and synthesize all sounds via pure Web Audio API.
- Don't: Never initialize or play Web Audio prior to the first user gesture, and never hide the persistent header sound mute/unmute switch.
- Don't: Never ship an empty zero-dollar initial view; always pre-populate realistic multi-week savings progress (31/52 weeks banked) and four partially filled goal jars so every liquid jar, odometer, and chart looks vibrant immediately on load.
- Don't: Never taint the HTML5 Canvas 2x PNG export with cross-origin assets; draw the snapshot strictly with bundled local fonts and vector Canvas primitives.
- Don't: Never introduce horizontal page overflow at 390x844 mobile or 1440x900 desktop, never emit source maps into dist/, and never require a backend server or login screen.
- Don't: Never scatter product labels, default balances, or challenge presets across components; keep all editable copy and numeric defaults centralized inside src/content.ts.

## Motion
- Tapping a 52-week savings tile triggers a crisp 180ms cubic-bezier(0.22, 1, 0.36, 1) tactile press detent, emerald fill sweep, subtle check-badge pop, and rising crystalline Web Audio chime.
- Goal jar liquid levels animate vertically over 520ms cubic-bezier(0.22, 1, 0.36, 1) while a restrained dual-layer SVG meniscus wave glides horizontally inside the clipped glass vessel.
- Dragging compound-growth sliders updates both SVG area curves, milestone badges, and numeric readouts smoothly at 60fps with zero layout jitter.
- Hovering over the SVG compound chart moves a vertical precision crosshair and snaps glowing indicator nodes onto the Baseline and Accelerated curves simultaneously.
- All numeric odometer totals smoothly interpolate on state updates, and every wave or transform motion degrades cleanly to crisp instant states under prefers-reduced-motion: reduce.

## Imagery
100% crisp code-crafted luminous fintech visual instruments: frosted-glass translucent cards over a soft CSS radial daylight mesh, four custom-drawn SVG beveled glass apothecary jars with animated clipped liquid waves and volumetric measurement ticks, interactive SVG compound-growth area curves and asset allocation donut chart, plus an offline HTML5 Canvas 2x PNG snapshot renderer—zero external stock imagery or remote CDNs.

## Tone
Luminous, Swiss-fintech precise, encouraging, and serene—crystal-clear numbers on frosted daylight glass with understated oceanic emerald and cobalt accents, free of casino-style hype.

---
— Prompt by VibeFather · https://vibefather.ai/t/new-year-savings-net-worth-goal-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
