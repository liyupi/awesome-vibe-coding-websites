# Elastic Bento Testimonial Marquee Wall

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade standalone UI component for [BRAND]: an elastic dual-row counter-scrolling bento testimonial marquee card that smoothly decelerates via RAF velocity damping on hover, lifts and spotlights focused quotes, and filters high-contrast impact metric tags. Present ONLY this single centered component on a pure uniform lilac-tinted studio backdrop (#F4F2FA) with zero headers, navigation bars, marketing paragraphs, or footers, and fold optional controls plus a copyable React/Tailwind TSX code drawer into a minimal bottom-right floating corner pill tagged with data-vf-stage-chrome.

- Audience: Product designers, SaaS founders, and frontend engineers looking for an expressive, tactile social-proof showcase component with smooth physics and instant drop-in TSX code.
- Goal: Deliver a vividly colored tonal-expressive bento marquee card (max-width 800px) that opens in full graceful counter-scrolling motion, highlights customer outcomes with strong visual hierarchy, adapts cleanly down to 390px mobile with zero overflow, and ships copyable TSX inside its corner drawer.
- Tone: Warm, confident, expressive, tactile, editorial product craft.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/bricolage-grotesque (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts for subpath-safe static hosting without source maps.
  - Import @fontsource/bricolage-grotesque (600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (500, 600) in src/main.tsx.
  - Keep all brand variables, 10 invented customer testimonials, categories, metric tags, and geometric avatar definitions centralized in src/content.ts.
  - Implement dual counter-scrolling tracks using a smooth requestAnimationFrame loop interpolating currentVelocity toward targetVelocity (lerp factor 0.08 per frame) so pointer hover gently glides speed down from 1.0x to 0.14x without harsh CSS animation snaps, seamlessly wrapping via modulo track width.
  - Synthesize soft Web Audio API tactile pops/ticks in src/sound.ts strictly after user gesture, controllable via the mute toggle in the bottom-right corner chrome pill.

## Variables
- [BRAND] — Product brand name (default: "Trellis Craft"). Fictional product name praised inside the verified customer testimonials.
- [RATING_SUMMARY] — Verified rating badge (default: "4.9 / 5 · 1,240 teams"). Compact social proof rating string shown in the top-left header pill.
- [HEADLINE_TAG] — Widget micro-title (default: "Customer Outcomes"). Short 2-3 word label anchoring the top-left of the bento marquee frame.
- [PRIMARY_CATEGORY] — Default filter category (default: "All"). Initial active metric filter tag (All, Velocity, Reliability, or Craft).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/elastic-bento-testimonial-marquee-wall in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Lilac Porcelain Backdrop `#F4F2FA` — Pure uniform full-viewport studio stage canvas behind the centered widget
- Pure Studio Shell `#FFFFFF` — Primary outer bento container frame and elevated spotlight quote surface
- Deep Plum Ink `#1A1330` — Primary quote text, author names, and active filter pill surface
- Muted Violet Slate `#5B5175` — Author roles, company names, and secondary filter text (WCAG AA compliant)
- Expressive Electric Violet `#6D28D9` — Primary accent, active spotlight ring, verified badges, and Velocity metric tint
- Warm Tangerine Coral `#EA580C` — Secondary bold tonal accent for Craft metric pills and warm bento highlight cards
- Botanical Emerald `#059669` — Reliability metric pill accent and verified status accents
- Tonal Card Pastels `#F3EEFF` — Soft expressive tonal fills alternating across bento cards (#F3EEFF lavender, #FFF2EA warm apricot, #ECFDF5 soft mint, #EEF5FF cool sky)

### Typography
- Widget Header & Highlight Metrics: Bricolage Grotesque (OFL), weights 600/700
- Customer Quotes & Author Details: Plus Jakarta Sans (OFL), weights 400/500/600/700
- Impact Numbers & TSX Code Drawer: JetBrains Mono (OFL), weights 500/600

### Layout & motion
- Spacing: Centered studio viewport (min-h-screen flex items-center justify-center p-4 sm:p-8). Outer bento marquee showcase card constrained to max-w-[800px] w-full with 20px–24px inner padding, 14px gap between dual marquee rows, and 14px gap between cards.
- Radius: 28px outer bento shell, 20px individual testimonial bento cards, 9999px pills on filter tabs, impact metric badges, and bottom-right corner chrome pill.
- Motion: Velocity-damped RAF counter-scrolling: Row 1 glides left at 34 px/s and Row 2 glides right at 28 px/s; hovering either track smoothly interpolates velocity down to 4.5 px/s over ~350ms without abrupt halting
- Motion: Elastic card spotlight lift on hover: focused card scales smoothly to 1.025 and lifts -4px with a crisp 2px #6D28D9/40 violet ring and elevated soft shadow while non-hovered cards soften to 0.78 opacity
- Motion: Filter tag pulse highlight: selecting Velocity, Reliability, or Craft softly dims non-matching cards to 0.48 opacity while boosting matching cards with vibrant tonal borders and crisp metric tag highlights
- Motion: Spring reveal (260ms cubic-bezier(0.22, 1, 0.36, 1)) for the optional pinned spotlight quote drawer inside the bottom of the card when a user clicks any testimonial
- Motion: Full prefers-reduced-motion compliance: stops continuous marquee drift while keeping horizontal drag/scroll, category filtering, hover spotlight, and quote pinning 100% interactive
- Imagery: 100% code-drawn expressive visuals: bespoke multi-shape geometric inline-SVG avatar emblems (distinct color-blocked abstract portraits/monograms for all 10 fictional customers), Lucide verified/star icons, and layered tonal card surfaces. Zero external image URLs.

## Pages & Sections
### [BRAND] — Elastic Bento Testimonial Marquee Wall (`index.html`)
1. **Pure Studio Stage Canvas** — A clean uniform lilac-tinted porcelain studio backdrop (#F4F2FA) framing ONLY the centered Elastic Bento Testimonial Marquee Wall card and the minimal bottom-right floating corner chrome pill. Zero top header, zero marketing hero text, zero page footer.
   Layout: Full viewport flex container (min-h-screen w-full flex items-center justify-center bg-[#F4F2FA] p-4 sm:p-8 overflow-x-hidden) centering the widget container marked data-vf-component-root (max-w-[800px] w-full).
   Motion: Immediately visible on frame one at full opacity with dual tracks already populated and moving.
2. **Compact Filter & Rating Header Bar** — Inside the top of the rounded bento card shell: left side displays '[HEADLINE_TAG]' in Bricolage Grotesque alongside a compact tonal badge showing '[RATING_SUMMARY]' with a golden star glyph; right side displays 4 tactile pill filters ('All', 'Velocity', 'Reliability', 'Craft') defaulting to '[PRIMARY_CATEGORY]'.
   Layout: Flex row with justify-between items-center flex-wrap gap-3 px-5 pt-5 pb-3.5 border-b border-[#EDE8F7]. Touch targets minimum 34px tall; wraps cleanly into two tight rows on 390px mobile.
   Motion: Active filter pill shifts cleanly with #1A1330 ink fill, white text, subtle spring press scale (0.97), and soft Web Audio click if enabled.
3. **Dual Counter-Scrolling Bento Marquee Stage** — Two stacked horizontal marquee tracks (5 distinct original customer quotes on Row 1, 5 on Row 2, seamlessly looped) featuring realistic fictional speakers praising [BRAND] (e.g., 'Nadia Okafor · Head of Platform, Birchline', 'Tomas Lind · Staff Engineer, Harborly', 'Soraia Mendes · Design Lead, Kilnwork', 'Hannah Cho · VP Product, Meadowkit', 'Devon Patel · Principal Architect, Fablegrid', 'Maren Solberg · Eng Manager, Driftwood', 'Leo Castellano · Founder, Copperleaf', 'Priya Nair · Frontend Lead, Mossy', 'Callum Reid · Systems Lead, Quiver', 'Elena Novak · Design Director, Sunbeam'). Cards alternate gently between two asymmetric bento widths (275px compact and 330px wide) and four curated tonal backgrounds (#F3EEFF, #FFF2EA, #ECFDF5, #EEF5FF), each containing: a vibrant top metric badge (e.g. '-64% release lag', '3.4x ship speed', '99.98% build pass', '+38% activation'), a crisp 2-line quote referencing [BRAND], and a bottom author strip with geometric SVG avatar emblem, name, role, and verified check icon.
   Layout: Overflow-hidden marquee viewport with left/right 48px CSS mask-image gradient fade so cards dissolve smoothly into the #FFFFFF bento shell. On 390px mobile, card widths scale gracefully to 248px–276px so at least one full quote card is always centered and legible with zero clipping.
   Motion: Smooth 60fps RAF counter-scrolling (Row 1 left, Row 2 right) with continuous velocity damping on pointer hover; hovering a card elevates it -4px with a crisp violet/coral ring and dims sibling cards gently.
4. **Interactive Pinned Quote Spotlight Footer** — A slim live interactive strip tucked along the bottom inside edge of the bento shell. By default it shows a subtle live metric summary ('3 categories · Hover to slow · Click any quote to spotlight') plus a quick metric tag counter matching the active filter; clicking any testimonial card expands this strip smoothly into a spotlight card displaying the selected quote in larger text, full outcome badge, author title, a 'Copy Quote' action, and a 'Close' button.
   Layout: Compact bar inside the bottom of the rounded-[28px] shell (px-5 py-3 bg-[#FAF8FF] border-t border-[#EDE8F7]), smoothly transitioning height without shaking the outer page.
   Motion: Smooth 240ms spring height/opacity transition when pinning or switching the spotlighted quote.
5. **Corner Stage Chrome & TSX Code Drawer** — Minimal floating corner pill pinned to bottom-right (16px inset) with data-vf-stage-chrome on its outer wrapper. Includes: (1) Glide speed toggle cycling 'Calm' / 'Brisk' / 'Pause', (2) Web Audio subtle click mute/unmute toggle, and (3) 'Code' toggle opening a crisp collapsible drawer (inside the same data-vf-stage-chrome wrapper) containing clean, copyable React + Tailwind TSX code for the Elastic Bento Marquee Wall with a one-click Copy TSX button.
   Layout: Fixed bottom-4 right-4 z-50 wrapper with data-vf-stage-chrome. Pill styled in frosted white (#FFFFFF/95) with #E5DDF5 border and soft violet shadow; collapsible drawer max-w-[520px] w-[calc(100vw-32px)] max-h-[70vh] positioned neatly above the pill.
   Motion: 220ms spring scale-and-fade open/close on code drawer; Copy TSX button swaps cleanly to an emerald check badge.

## Assets
- font: Self-host Bricolage Grotesque (@fontsource/bricolage-grotesque), Plus Jakarta Sans (@fontsource/plus-jakarta-sans), and JetBrains Mono (@fontsource/jetbrains-mono) via npm; zero CDN links.
- icon: Use lucide-react (ISC) for verified badges, filter stars, pause/play, audio mute, copy, and code drawer icons; draw 10 distinct geometric duotone SVG avatar emblems inline in code.

## Don'ts
- Do NOT wrap the component in a full landing page, header navbar, hero title block, pricing section, or page footer.
- Do NOT omit data-vf-stage-chrome on the bottom-right floating controls pill and code drawer outer wrapper.
- Do NOT use harsh CSS animation-play-state pausing that causes jarring jumps; use smooth RAF velocity interpolation.
- Do NOT invent or display calendar years, post dates, or timestamps on any testimonial card.
- Do NOT use real brand names, real people's names, external avatar image URLs, or competitor names anywhere in copy or code.
- Do NOT make external network requests, load CDN stylesheets/scripts, or emit source maps in dist/.

---
— Prompt by VibeFather · https://vibefather.ai/t/elastic-bento-testimonial-marquee-wall · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
