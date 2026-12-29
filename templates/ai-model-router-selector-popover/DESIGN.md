---
name: "AI Model Router Selector Popover"
rounded: "full"
colors:
  obsidian_precision_void: "#090A0F"
  elevated_popover_slate: "#11131B"
  interactive_row_surface: "#191C28"
  precision_hairline_border: "#262A38"
  crisp_titanium_ink: "#F4F6FB"
  cool_zinc_muted: "#8E96AB"
  electric_indigo_focus: "#6366F1"
  telemetry_cyan: "#22D3EE"
  emerald_fast_signal: "#34D399"
  star_pin_amber: "#FBBF24"
typography:
  model_titles_trigger_label: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  search_input_descriptions_controls: { family: "Inter", weights: [400, 500, 600] }
  speed_context_cost_shortcut_micro_badges: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Zero-chrome centered studio stage (min-h-screen flex items-center justify-center p-3 sm:p-8). Trigger pill and open floating popover share a cohesive vertical stack constrained to w-full max-w-[480px] with an 8px floating gap between trigger and panel. Model rows use comfortable 10px vertical and 12px horizontal padding with 8px gaps between tabular micro-badges."
radius: "Precision soft-technical geometry: 14px outer popover shell, 10px trigger pill and search field, 8px model row highlight cards and segmented effort track, 6px telemetry micro-badges, and 9999px status indicator dots and corner chrome pill."
---

# AI Model Router Selector Popover — Design System

## Overview
A standalone museum-grade multi-model AI router selector popover rendered on a pure uniform obsidian studio canvas. Opens directly in its signature active state with the anchored model trigger pill above an open floating picker featuring instant search, capability tabs, pinned favorites, tiered model rows with speed/context/cost micro-badges, and an inline reasoning effort switch.

- Audience: AI application engineers, design engineers, product teams building chat interfaces, code editors, and multi-model orchestration tools.
- Tone: Refined, optical precision-dark engineering — deep layered slate surfaces with crisp inner 1px specular bevels, electric indigo focus states, and razor-sharp tabular numbers.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Precision Void** `#090A0F` — Flat uniform studio canvas backdrop in default dark mode (zero background clutter)
- **Elevated Popover Slate** `#11131B` — Primary floating popover panel and trigger pill surface with subtle 1px inner top highlight
- **Interactive Row Surface** `#191C28` — Hovered, keyboard-focused, and selected model row fill plus search input well
- **Precision Hairline Border** `#262A38` — Crisp 1px outer popover ring, section dividers, and micro-badge borders
- **Crisp Titanium Ink** `#F4F6FB` — Model names, active trigger label, and selected segmented switch text
- **Cool Zinc Muted** `#8E96AB` — Section eyebrows, provider subtitles, inactive tab labels, and cost annotations
- **Electric Indigo Focus** `#6366F1` — Selected model indicator, sliding reasoning effort thumb, active search focus ring, and primary routing badge
- **Telemetry Cyan** `#22D3EE` — High-speed throughput micro-badge icon, context window accent, and Auto-Fallback active indicator
- **Emerald Fast Signal** `#34D399` — Live router availability dot and ultra-fast latency badge accent
- **Star Pin Amber** `#FBBF24` — Active pinned favorite star icon and frontier reasoning spark

## Typography
- **Model Titles & Trigger Label** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Search Input, Descriptions & Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Speed, Context, Cost & Shortcut Micro-Badges** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Zero-chrome centered studio stage (min-h-screen flex items-center justify-center p-3 sm:p-8). Trigger pill and open floating popover share a cohesive vertical stack constrained to w-full max-w-[480px] with an 8px floating gap between trigger and panel. Model rows use comfortable 10px vertical and 12px horizontal padding with 8px gaps between tabular micro-badges.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn vector craft: 4 original geometric inline SVG model-family glyphs (18x18px crisp diamond-wing for Kestrel Labs, concentric solar-ring for Helios Foundry, faceted hexagon-prism for Nordic Compute, and orbital-arc for Aether Open) plus Lucide icons. Zero external images or real provider logos.

## Shapes
- Border radius: Precision soft-technical geometry: 14px outer popover shell, 10px trigger pill and search field, 8px model row highlight cards and segmented effort track, 6px telemetry micro-badges, and 9999px status indicator dots and corner chrome pill. (token: `full`)

## Components
- Pure Obsidian Studio Stage (Full-viewport flex stage (min-h-screen w-full flex items-center justify-center p-3 sm:p-8) holding one centered component column (w-full max-w-[480px]). Fits cleanly inside 390x844 mobile with zero horizontal overflow.)
- Anchored Model Trigger Pill (Inline-flex or full-width compact pill (h-11 px-3.5 rounded-[10px] bg-[#11131B] border border-[#262A38] shadow-[inset_0_1px_0_rgba(255,255,255,0.06),0_10px_30px_rgba(0,0,0,0.45)]) aligned flush with the top-left of the 480px popover container.)
- Instant Search & Capability Filter Bar (Padded header block (p-3 border-b border-[#222634]) with search input row above a horizontally scrollable or tight flex tab strip that stays single-row cleanly even on 390px screens.)
- Pinned Favorites & Tiered Model Catalog (Compact structured rows (px-3 py-2.5 rounded-[8px] flex items-center justify-between gap-2) with inner 1px indigo tint border on the selected model. On 390px mobile, telemetry micro-badges stack cleanly onto a tidy second sub-row under the model name so text never clips or overflows horizontally.)
- Reasoning Effort Switch & Routing Footer (Two compact rows inside px-3 py-2.5 with clean flex wrapping on 390px mobile so the effort segmented track and Auto-Fallback switch stay >= 36px touch-friendly without horizontal overflow.)
- Floating Corner Studio Chrome & Code Drawer (Fixed bottom-right pill (fixed bottom-4 right-4 z-40) carrying data-vf-stage-chrome; collapsible slide-over drawer (max-w-[520px] w-[calc(100vw-24px)]) with Escape-to-close.)

## Do's and Don'ts
- Don't: Do NOT add permanent top headers, hero headlines, sidebars, marketing paragraphs, or page footers around the centered component — keep the studio stage 100% zero-chrome.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the bottom-right floating corner chrome pill or its collapsible TSX code drawer.
- Don't: Do NOT render the popover closed by default — it must open directly in its signature active state with the trigger pill, search bar, pinned favorites, model rows, and reasoning effort switch immediately visible.
- Don't: Do NOT stretch the popover across 1440px — lock its desktop max-width to 480px so its proportions match a real reusable AI workspace component.
- Don't: Do NOT use any real AI lab names, commercial model names, trademarks, competitor names, or recognizable third-party logos anywhere in the UI, sample catalog, or TSX snippet.
- Don't: Do NOT include calendar dates, release years, or real benchmark leaderboard citations anywhere in the UI or copy.
- Don't: Do NOT make external network requests, load CDN fonts/scripts, or ship source maps (build.sourcemap must be false and base must be './').
- Don't: Do NOT allow horizontal overflow on 390x844 mobile or omit prefers-reduced-motion fallbacks.
- Don't: Do NOT mention VibeFather anywhere on the main canvas (optional [CREDIT] belongs strictly inside the collapsed code drawer).

## Motion
- Popover open/close spring: toggling the trigger pill reveals or collapses the floating panel with a crisp 190ms cubic-bezier(0.22, 1, 0.36, 1) translateY(-4px -> 0) and scale(0.985 -> 1) transition (defaults open on initial load).
- Sliding capability tab & effort indicator: switching filter tabs (All / Reasoning / Fast / Code / Open) or reasoning effort levels (Low / Med / High / Max) glides an indigo-tinted pill smoothly across the track in 180ms.
- Row hover & keyboard glide: active highlight tracks pointer hover and arrow-key focus cleanly with a subtle 120ms background tint and crisp left 2px electric indigo accent bar on the selected model.
- Pin star spring: toggling a model's star icon gives a subtle 160ms scale pop (1 -> 1.18 -> 1) and smoothly updates the Pinned count badge.
- Live telemetry counter settle: changing model or reasoning effort updates the footer TTFT and $/1M readout with a brief 180ms cyan shimmer accent.
- All animations respect prefers-reduced-motion: reduce by disabling scale/translate motion while retaining clear state transitions.

## Imagery
100% code-drawn vector craft: 4 original geometric inline SVG model-family glyphs (18x18px crisp diamond-wing for Kestrel Labs, concentric solar-ring for Helios Foundry, faceted hexagon-prism for Nordic Compute, and orbital-arc for Aether Open) plus Lucide icons. Zero external images or real provider logos.

## Tone
Refined, optical precision-dark engineering — deep layered slate surfaces with crisp inner 1px specular bevels, electric indigo focus states, and razor-sharp tabular numbers.

---
— Prompt by VibeFather · https://vibefather.ai/t/ai-model-router-selector-popover · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
