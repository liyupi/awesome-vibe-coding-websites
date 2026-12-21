# Christmas Year-in-Review Deck Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a magazine-grade, high-conversion **10-Slide Interactive Christmas Year-in-Review & Holiday Gratitude Presentation Deck Studio** for '[ORG_NAME]' titled '[DECK_SUBTITLE]', spotlighting flagship milestone '[HERO_METRIC]' and signed '[CLOSING_SENDER]'. Defaulting to a stunning editorial **Nordic Pine & Cream** aesthetic (`#F5F0E6` warm cream presentation canvas, `#153428` deep Nordic evergreen hero slides, `#9E2130` holiday cranberry accents, `#C89B3C` brushed antique gold data highlights, `#1C2522` crisp editorial ink) with instant theme switching to `Midnight Champagne`, `Velvet Cranberry`, and `Frost Minimal`, architect 24+ modular TypeScript files: (1) **10 Hand-Crafted Interactive Slides (Zero Generic Bullet Lists!)** — Slide 1 Hero Cover (`[ORG_NAME]`, `[DECK_SUBTITLE]`, animated golden star emblem & snowfall), Slide 2 Animated 4-Metric KPI Showcase (`[HERO_METRIC]` + 3 animated spring counters), Slide 3 Interactive 4-Season Journey Arc (click Spring/Summer/Autumn/Winter nodes to inspect milestone cards!), Slide 4 Interactive Radial / Donut Impact & Regional Reach SVG Visualization with hover tooltips, Slide 5 Top 3 Product / Craft Releases Bento Showcase, Slide 6 **Clickable Team Gratitude Gift-Box Wall** (6 beautifully wrapped holiday boxes—clicking unwraps ribbons with micro-confetti to reveal heartfelt team & customer thank-you notes!), Slide 7 Community Voices Quote Carousel, Slide 8 Craft & Delight Bar Breakdown, Slide 9 Horizon Ahead · Next Season Vision Pillars, Slide 10 Warm Holiday Toast & Interactive Snow-Burst Signature Card (`[CLOSING_SENDER]`); (2) **Keynote Studio Chrome, Slide Filmstrip & Fullscreen Presenter Mode** — crisp left/bottom thumbnail filmstrip for all 10 slides, keyboard `←/→/Space` navigation, live **Edit Deck Content Drawer** (live-edits `[ORG_NAME]`, subtitle, flagship KPI, gift notes & closing toast!), **Presenter Mode** hiding studio chrome with an interactive glowing golden **Laser Pointer Trail**, and subtle toggleable Snowfall Overlay; (3) **Procedural Winter Chime & Page-Glide Web Audio** — soft wooden/celesta slide transitions, gift-unwrap ribbon chimes & finale toast chord; and (4) **Live `#gift=` Interactive Deck Link, 2x High-DPI Slide PNG & 20s Automated Keynote Highlight `.webm` Reel Exporter**!

- Audience: Founders, SaaS teams, design agencies, newsletters, and creators delivering a memorable holiday annual review to customers, investors, or teammates.
- Goal: Prove that a web presentation deck can feel 10x more alive, joyful, and premium than static slides—combining real interactive data storytelling with festive warmth.
- Tone: Editorial keynote sophistication: crisp serif display headlines, generous architectural margins, tactile gold-and-pine charts, and genuine human gratitude.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle pure-Latin @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 24+ modular TypeScript files across src/deck/ (deckTypes.ts, defaultDeckData.ts rich zero-year holiday review data for all 10 slides, deckThemes.ts 4 complete editorial color palettes, AmbientSnowCanvas.tsx subtle toggleable snowfall layer, LaserPointerCanvas.tsx smooth golden pointer trail for Presenter Mode), src/slides/ (Slide01Cover.tsx, Slide02KpiGrid.tsx, Slide03SeasonArc.tsx, Slide04ImpactChart.tsx, Slide05HighlightsBento.tsx, Slide06GratitudeGiftWall.tsx interactive unwrappable gift boxes!, Slide07VoicesCarousel.tsx, Slide08DelightMetrics.tsx, Slide09NextSeason.tsx, Slide10HolidayToast.tsx), src/audio/ (deckAudio.ts Web Audio gentle celesta slide chime, gift unwrap pop & finale toast sparkle + MediaStreamDestination), src/store/ (deckStore.ts with #gift= shareable state), src/exporters/ (exportDeckMedia.ts 2x Canvas-rendered Slide PNG + 20s Auto-Advancing Deck Highlight WebM), and src/components/ (DeckHeader.tsx, SlideStage.tsx, SlideFilmstrip.tsx, DeckEditorDrawer.tsx, ExportModal.tsx).
  - Open immediately on Slide 1 ('[ORG_NAME] · Annual Holiday Review') in the sunlit 'Nordic Pine & Cream' theme with crisp Slide 1/10 badge, clean thumbnail filmstrip, prominent `Next Slide →` & `Present Mode` actions, and subtle ambient snow.
  - Ensure ZERO calendar years anywhere in any of the 10 slides, crisp 390x844 mobile slide presentation with swipe/tap controls, zero console errors, and zero <a href='./'> links.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion: navigate across all 10 slides (specifically verifying interactive Season Arc on Slide 3, radial chart on Slide 4, clickable Gift Wall unwrapping on Slide 6, and Toast burst on Slide 10), switch all 4 themes, toggle Presenter Mode, edit org name/metric live, test #gift= URL, and test PNG/WebM export modal.

## Variables
- [ORG_NAME] — Company or team name (default: "Cedar & Co."). Brand or team featured on the holiday deck
- [DECK_SUBTITLE] — Presentation cover subtitle (default: "A Season of Craft, Growth & Gratitude"). Timeless cover subtitle without calendar years
- [HERO_METRIC] — Headline annual milestone (default: "240,000+"). Hero animated counter on Slide 2
- [CLOSING_SENDER] — Closing toast signature (default: "Warmest Wishes · The Cedar & Co. Team"). Displayed on the Slide 10 holiday finale
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/christmas-year-in-review-deck-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/christmas-year-in-review-deck-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/christmas-year-in-review-deck-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
