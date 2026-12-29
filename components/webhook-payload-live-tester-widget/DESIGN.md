---
name: "Webhook Payload Live Tester Widget"
rounded: "none"
colors:
  obsidian_studio_void: "#050608"
  graphite_panel_surface: "#0C0E13"
  carbon_well: "#12161F"
  stark_grid_hairline: "#252B37"
  chalk_primary_ink: "#F3F5F8"
  slate_muted_ink: "#8B95A7"
  signal_emerald: "#10B981"
  throttle_amber: "#F59E0B"
  electric_cyan: "#38BDF8"
  fault_crimson: "#F43F5E"
typography:
  component_display_section_labels: { family: "Space Grotesk", weights: [500, 600, 700] }
  interface_controls_microcopy: { family: "Inter", weights: [400, 500, 600] }
  json_payload_hmac_digest_telemetry_numbers: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Zero-chrome centered studio viewport (min-h-screen flex items-center justify-center p-4 sm:p-8). Component outer shell constrained to realistic reusable widget dimensions (w-full max-w-[740px]). Strict 1px internal stark-grid divisions with 12px–16px cell padding, 8px compact control gaps, and tabular-nums alignment on every millisecond and byte counter."
radius: "Stark architectural precision: 4px outer card corners, 2px internal control badges, 0px flush internal grid dividers where panes meet the outer border, and 9999px only for live telemetry status dots and the tiny bottom-right corner chrome pill."
---

# Webhook Payload Live Tester Widget — Design System

## Overview
A standalone museum-grade interactive webhook payload live tester UI component rendered on a zero-chrome uniform studio stage. Developers pick an event schema, inspect and rotate browser-computed HMAC-SHA256 signing headers, fire simulated live deliveries with an animated latency sparkline, and inspect color-coded 200 OK, 429 rate-limit, and 503 retry responses.

- Audience: Backend engineers, API product designers, developer-experience teams, and SaaS founders embedding interactive webhook sandboxes inside documentation or dashboards.
- Tone: Architectural, surgical, high-contrast developer instrumentation — crisp monochrome hairlines anchored by vivid emerald 200 telemetry and electric amber 429 throttle signals.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Studio Void** `#050608` — Flat uniform full-viewport stage canvas in default dark mode (zero gradients or noise clutter)
- **Graphite Panel Surface** `#0C0E13` — Primary webhook tester widget background separated from the void by crisp 1px stark hairlines
- **Carbon Well** `#12161F` — Code editor well, interactive segmented controls, and telemetry sub-cells
- **Stark Grid Hairline** `#252B37` — Architectural 1px grid rules, structural borders, and column dividers
- **Chalk Primary Ink** `#F3F5F8` — Primary monospace values, active buttons, and high-contrast headings
- **Slate Muted Ink** `#8B95A7` — Field labels, line numbers, secondary telemetry annotations, and inactive tabs
- **Signal Emerald** `#10B981` — HTTP 200 OK status badge, verified HMAC lock state, latency sparkline bars, and active Send telemetry pulse
- **Throttle Amber** `#F59E0B` — HTTP 429 rate-limit response badge, retry countdown bar, and JSON numeric token highlights
- **Electric Cyan** `#38BDF8` — JSON key highlights, HMAC digest verification sheen, and interactive focus ring
- **Fault Crimson** `#F43F5E` — HTTP 503 transient failure badge and error state trace bar

## Typography
- **Component Display & Section Labels** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Interface Controls & Microcopy** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **JSON Payload, HMAC Digest & Telemetry Numbers** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Zero-chrome centered studio viewport (min-h-screen flex items-center justify-center p-4 sm:p-8). Component outer shell constrained to realistic reusable widget dimensions (w-full max-w-[740px]). Strict 1px internal stark-grid divisions with 12px–16px cell padding, 8px compact control gaps, and tabular-nums alignment on every millisecond and byte counter.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn developer instrumentation: crisp inline SVG latency trace sparkline with gridlines and hover tooltips, segmented timing breakdown bar, geometric 16px brand mark SVG, and Lucide vector icons. Zero external images or raster bitmaps.

## Shapes
- Border radius: Stark architectural precision: 4px outer card corners, 2px internal control badges, 0px flush internal grid dividers where panes meet the outer border, and 9999px only for live telemetry status dots and the tiny bottom-right corner chrome pill. (token: `none`)

## Components
- Pure Obsidian Studio Stage (Full-viewport flex stage (min-h-screen w-full flex items-center justify-center p-3 sm:p-8) with subtle optional architectural corner crosshair ticks strictly on the widget frame itself (not cluttering the backdrop). On 390px mobile, stacks cleanly with 12px outer padding and zero horizontal overflow.)
- Top Stark-Grid Command Bar (Two-zone stark horizontal bar inside the card header (flex flex-col sm:flex-row sm:items-center justify-between gap-2.5 px-4 py-3 border-b border-[#252B37]). On 390px mobile, the URL row wraps above the event selector and full-width Send Event button with >= 44px touch height.)
- Payload & HMAC Signing Inspector (Left pane occupying ~57% width on desktop (sm:w-[57%] border-b sm:border-b-0 sm:border-r border-[#252B37] flex flex-col) and full width on mobile. Code block uses JetBrains Mono 12px/1.6 inside a #12161F well with internal overflow-x-auto so long hashes never break the 390px viewport.)
- Live Delivery Telemetry & Response Trace (Right pane occupying ~43% width on desktop (sm:w-[43%] flex flex-col divide-y divide-[#252B37]) and full width stacked cleanly below on mobile. All SVG charts scale responsively with viewBox preserving exact aspect ratio.)
- Delivery History Rail (Horizontal flex bar (flex flex-wrap items-center justify-between gap-2 px-4 py-2 bg-[#090B10] border-t border-[#252B37]). Wraps gracefully on 390px mobile without horizontal overflow.)
- Floating Corner Studio Chrome & Code Drawer (Fixed bottom-right pill (fixed bottom-4 right-4 z-40) with data-vf-stage-chrome attribute; collapsible slide-over drawer (max-w-[520px] w-[calc(100vw-24px)]) anchored right with backdrop dim and Escape-to-close.)

## Do's and Don'ts
- Don't: Do NOT add permanent page headers, marketing headlines, hero subtitles, sidebars, or page footers around the centered component — keep the studio stage 100% zero-chrome.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the bottom-right floating corner chrome pill or its collapsible TSX code drawer.
- Don't: Do NOT open in an empty or un-dispatched state — initialize directly in the active 200 OK delivered state with populated payload JSON, computed HMAC-SHA256 digest, and 12-point latency sparkline.
- Don't: Do NOT stretch the component across 1440px — lock its desktop max-width to 740px so its CSS proportions stay realistic and directly reusable.
- Don't: Do NOT include any real payment, cloud, or developer brand names, competitor names, or recognizable third-party logos anywhere in UI copy, payloads, or code snippets.
- Don't: Do NOT display calendar dates, release years, or ISO timestamps anywhere in the UI or webhook payloads — use monotonic sequence IDs, nonces, and millisecond durations instead.
- Don't: Do NOT make any external HTTP requests, load CDN fonts/scripts, or ship source maps (build.sourcemap must be false and base must be './').
- Don't: Do NOT allow horizontal page overflow on 390x844 mobile or skip prefers-reduced-motion handling.
- Don't: Do NOT mention VibeFather anywhere on the main canvas (optional [CREDIT] belongs strictly inside the collapsed code drawer).

## Motion
- Dispatch signal sweep: clicking Send Event runs a crisp 320ms horizontal emerald or amber energy trace across the top 1px hairline border while the button displays an inline spinner and transitions cleanly into the completed delivery state.
- Sparkline bar impulse: each completed delivery appends a new vertical SVG bar that rises from baseline over 240ms cubic-bezier(0.22, 1, 0.36, 1) with a brief terminal dot flare.
- HMAC secret rotation flash: clicking Rotate Secret updates the secret token, recomputes the live SHA-256 hex digest, and flashes a subtle 280ms cyan highlight across the signature string.
- Tactile press detents: primary Send Event button and segmented controls depress smoothly (scale 0.98 over 90ms) with crisp border contrast shifts on hover and keyboard focus.
- 429 retry countdown sweep: when simulating a 429 rate-limit response, an amber progress rail counts down smoothly over 3 seconds and enables a glowing Retry Now action.
- All motion respects prefers-reduced-motion: reduce by switching transitions to instant opacity or state updates.

## Imagery
100% code-drawn developer instrumentation: crisp inline SVG latency trace sparkline with gridlines and hover tooltips, segmented timing breakdown bar, geometric 16px brand mark SVG, and Lucide vector icons. Zero external images or raster bitmaps.

## Tone
Architectural, surgical, high-contrast developer instrumentation — crisp monochrome hairlines anchored by vivid emerald 200 telemetry and electric amber 429 throttle signals.

---
— Prompt by VibeFather · https://vibefather.ai/t/webhook-payload-live-tester-widget · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
