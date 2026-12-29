---
name: "Elastic Bento Testimonial Marquee Wall"
rounded: "full"
colors:
  lilac_porcelain_backdrop: "#F4F2FA"
  pure_studio_shell: "#FFFFFF"
  deep_plum_ink: "#1A1330"
  muted_violet_slate: "#5B5175"
  expressive_electric_violet: "#6D28D9"
  warm_tangerine_coral: "#EA580C"
  botanical_emerald: "#059669"
  tonal_card_pastels: "#F3EEFF"
typography:
  widget_header_highlight_metrics: { family: "Bricolage Grotesque", weights: [600, 700] }
  customer_quotes_author_details: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  impact_numbers_tsx_code_drawer: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "Centered studio viewport (min-h-screen flex items-center justify-center p-4 sm:p-8). Outer bento marquee showcase card constrained to max-w-[800px] w-full with 20px–24px inner padding, 14px gap between dual marquee rows, and 14px gap between cards."
radius: "28px outer bento shell, 20px individual testimonial bento cards, 9999px pills on filter tabs, impact metric badges, and bottom-right corner chrome pill."
---

# Elastic Bento Testimonial Marquee Wall — Design System

## Overview
Build a museum-grade standalone UI component for [BRAND]: an elastic dual-row counter-scrolling bento testimonial marquee card that smoothly decelerates via RAF velocity damping on hover, lifts and spotlights focused quotes, and filters high-contrast impact metric tags. Present ONLY this single centered component on a pure uniform lilac-tinted studio backdrop (#F4F2FA) with zero headers, navigation bars, marketing paragraphs, or footers, and fold optional controls plus a copyable React/Tailwind TSX code drawer into a minimal bottom-right floating corner pill tagged with data-vf-stage-chrome.

- Audience: Product designers, SaaS founders, and frontend engineers looking for an expressive, tactile social-proof showcase component with smooth physics and instant drop-in TSX code.
- Tone: Warm, confident, expressive, tactile, editorial product craft.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Lilac Porcelain Backdrop** `#F4F2FA` — Pure uniform full-viewport studio stage canvas behind the centered widget
- **Pure Studio Shell** `#FFFFFF` — Primary outer bento container frame and elevated spotlight quote surface
- **Deep Plum Ink** `#1A1330` — Primary quote text, author names, and active filter pill surface
- **Muted Violet Slate** `#5B5175` — Author roles, company names, and secondary filter text (WCAG AA compliant)
- **Expressive Electric Violet** `#6D28D9` — Primary accent, active spotlight ring, verified badges, and Velocity metric tint
- **Warm Tangerine Coral** `#EA580C` — Secondary bold tonal accent for Craft metric pills and warm bento highlight cards
- **Botanical Emerald** `#059669` — Reliability metric pill accent and verified status accents
- **Tonal Card Pastels** `#F3EEFF` — Soft expressive tonal fills alternating across bento cards (#F3EEFF lavender, #FFF2EA warm apricot, #ECFDF5 soft mint, #EEF5FF cool sky)

## Typography
- **Widget Header & Highlight Metrics** — Bricolage Grotesque (OFL), weights 600/700. Self-host the font files.
- **Customer Quotes & Author Details** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Impact Numbers & TSX Code Drawer** — JetBrains Mono (OFL), weights 500/600. Self-host the font files.

## Layout
- Spacing system: Centered studio viewport (min-h-screen flex items-center justify-center p-4 sm:p-8). Outer bento marquee showcase card constrained to max-w-[800px] w-full with 20px–24px inner padding, 14px gap between dual marquee rows, and 14px gap between cards.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn expressive visuals: bespoke multi-shape geometric inline-SVG avatar emblems (distinct color-blocked abstract portraits/monograms for all 10 fictional customers), Lucide verified/star icons, and layered tonal card surfaces. Zero external image URLs.

## Shapes
- Border radius: 28px outer bento shell, 20px individual testimonial bento cards, 9999px pills on filter tabs, impact metric badges, and bottom-right corner chrome pill. (token: `full`)

## Components
- Pure Studio Stage Canvas (Full viewport flex container (min-h-screen w-full flex items-center justify-center bg-[#F4F2FA] p-4 sm:p-8 overflow-x-hidden) centering the widget container marked data-vf-component-root (max-w-[800px] w-full).)
- Compact Filter & Rating Header Bar (Flex row with justify-between items-center flex-wrap gap-3 px-5 pt-5 pb-3.5 border-b border-[#EDE8F7]. Touch targets minimum 34px tall; wraps cleanly into two tight rows on 390px mobile.)
- Dual Counter-Scrolling Bento Marquee Stage (Overflow-hidden marquee viewport with left/right 48px CSS mask-image gradient fade so cards dissolve smoothly into the #FFFFFF bento shell. On 390px mobile, card widths scale gracefully to 248px–276px so at least one full quote card is always centered and legible with zero clipping.)
- Interactive Pinned Quote Spotlight Footer (Compact bar inside the bottom of the rounded-[28px] shell (px-5 py-3 bg-[#FAF8FF] border-t border-[#EDE8F7]), smoothly transitioning height without shaking the outer page.)
- Corner Stage Chrome & TSX Code Drawer (Fixed bottom-4 right-4 z-50 wrapper with data-vf-stage-chrome. Pill styled in frosted white (#FFFFFF/95) with #E5DDF5 border and soft violet shadow; collapsible drawer max-w-[520px] w-[calc(100vw-32px)] max-h-[70vh] positioned neatly above the pill.)

## Do's and Don'ts
- Don't: Do NOT wrap the component in a full landing page, header navbar, hero title block, pricing section, or page footer.
- Don't: Do NOT omit data-vf-stage-chrome on the bottom-right floating controls pill and code drawer outer wrapper.
- Don't: Do NOT use harsh CSS animation-play-state pausing that causes jarring jumps; use smooth RAF velocity interpolation.
- Don't: Do NOT invent or display calendar years, post dates, or timestamps on any testimonial card.
- Don't: Do NOT use real brand names, real people's names, external avatar image URLs, or competitor names anywhere in copy or code.
- Don't: Do NOT make external network requests, load CDN stylesheets/scripts, or emit source maps in dist/.

## Motion
- Velocity-damped RAF counter-scrolling: Row 1 glides left at 34 px/s and Row 2 glides right at 28 px/s; hovering either track smoothly interpolates velocity down to 4.5 px/s over ~350ms without abrupt halting
- Elastic card spotlight lift on hover: focused card scales smoothly to 1.025 and lifts -4px with a crisp 2px #6D28D9/40 violet ring and elevated soft shadow while non-hovered cards soften to 0.78 opacity
- Filter tag pulse highlight: selecting Velocity, Reliability, or Craft softly dims non-matching cards to 0.48 opacity while boosting matching cards with vibrant tonal borders and crisp metric tag highlights
- Spring reveal (260ms cubic-bezier(0.22, 1, 0.36, 1)) for the optional pinned spotlight quote drawer inside the bottom of the card when a user clicks any testimonial
- Full prefers-reduced-motion compliance: stops continuous marquee drift while keeping horizontal drag/scroll, category filtering, hover spotlight, and quote pinning 100% interactive

## Imagery
100% code-drawn expressive visuals: bespoke multi-shape geometric inline-SVG avatar emblems (distinct color-blocked abstract portraits/monograms for all 10 fictional customers), Lucide verified/star icons, and layered tonal card surfaces. Zero external image URLs.

## Tone
Warm, confident, expressive, tactile, editorial product craft.

---
— Prompt by VibeFather · https://vibefather.ai/t/elastic-bento-testimonial-marquee-wall · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
