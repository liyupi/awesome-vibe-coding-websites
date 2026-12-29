# Neo-Chinese Contemporary Tea House Salon

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Neo-Chinese contemporary tea house salon and wood-fired stoneware gallery website. Built on a Xuan-paper ivory ground with sumi ink-indigo typography, cinnabar-red seal accents, and celadon jade highlights, it features bespoke ceramic and tea photography, an interactive gongfu steeping calculator with live timer, a filterable stoneware gallery drawer, and private courtyard reservation.

- Audience: Specialty tea collectors, ceramic and craft lovers, architecture-minded locals, and guests booking serene private tea tastings.
- Goal: Establish cultural depth and quiet visual authority while inviting visitors to explore gongfu steeping craft, collect wood-fired vessels, and book private courtyard tastings.
- Tone: Poetic, restrained, scholarly, and warmly hospitable—honoring classical paper-and-ink rhythm with crisp modern clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/noto-serif (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so static builds resolve cleanly under relative URLs.
  - Import @fontsource/noto-serif (400, 500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/ibm-plex-mono (400, 500) in src/main.tsx and map them in tailwind.config.ts.
  - Keep all tea cultivars, gongfu steeping tables, stoneware items, courtyard pavilions, FAQs, and image paths centralized in src/content.ts.
  - Persist the latest courtyard reservation pass and bookmarked stoneware inquiries in localStorage using a key derived from [BRAND].

## Variables
- [BRAND] — Tea salon name (default: "Qinglan Pavilion"). Fictional contemporary tea house and stoneware salon name
- [DISTRICT] — City and quarter (default: "West Lake Foothills, Hangzhou"). Neighborhood shown in header and courtyard address
- [TAGLINE] — Editorial hero statement (default: "High-mountain spring harvests and wood-fired stoneware gathered inside a quiet Xuan-paper courtyard."). Short poetic introduction
- [TEA_MASTER] — Resident tea master (default: "Shen Wenyuan"). Fictional tea master credited in steeping notes
- [PRIMARY_CTA] — Primary hero CTA (default: "Reserve Courtyard Seating"). Scrolls to the private courtyard booking studio
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/neo-chinese-contemporary-tea-house-salon in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/neo-chinese-contemporary-tea-house-salon?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/neo-chinese-contemporary-tea-house-salon · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
