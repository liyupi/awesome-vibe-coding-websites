# Certificate Award Diploma Generator

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A crisp offline Certificate & Course Diploma visual-asset studio with split live editor, 4 museum-grade editorial themes, embossed vector seal & calligraphic signature styles, a Batch Graduate Name Switcher, localStorage saved templates, genuine 2x high-DPI HTML5 Canvas PNG export, and full-bleed landscape @media print PDF export.

- Audience: Cohort course instructors, workshop hosts, design schools, and technical communities issuing high-craft completion certificates without external SaaS watermarks.
- Goal: Make designing, personalizing across a batch of graduates, and exporting crisp 2x PNG or PDF certificates effortless and completely offline.
- Tone: Timeless ceremonial print craft—restrained typography, finely proportioned borders, and crisp studio controls.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist`. No backend, no server code, no external APIs.
- Setup:
  - npm install

## Variables
- [ACADEMY_NAME] — Issuing school or guild (default: "Meridian Design Academy"). Invented academy or workshop host name
- [RECIPIENT_NAME] — Default recipient name (default: "Soraia Mendes"). Invented graduate name displayed on diploma
- [COURSE_TITLE] — Program or award title (default: "Interactive Typography & Motion Systems"). Course or honor name
- [INSTRUCTOR_NAME] — Signatory instructor (default: "Julian Mercer, Program Director"). Name beneath vector signature rule
- [COHORT_LABEL] — Cohort or honor badge (default: "Autumn Cohort · With Distinction"). Timeless issue label (no calendar year)
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/certificate-award-diploma-generator in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- studio-charcoal `#14161A` — Dark studio toolbar framing the bright paper diploma
- panel-stone `#1C1F26` — Left compact editor controls surface
- ivory-vellum `#FAF6EE` — Default Classic Ivory Guilloche diploma paper
- diploma-ink `#1A1917` — Primary serif typography on light certificate themes
- antique-gold `#B89047` — Embossed crest seal, double borders & foil accents
- navy-folio `#102136` — Midnight Navy Gold Foil alternate certificate theme

### Typography
- Recipient display name, diploma title & academy masthead: Cormorant Garamond (OFL), weights 500/600/700
- Studio controls, course citations & signatory titles: Plus Jakarta Sans (OFL), weights 400/500/600
- Credential ID (#MDA-8492), cohort markers & PNG specs: IBM Plex Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Full-viewport split studio on 1440x900 desktop (360px scrollable editor left + centered landscape 1.414:1 diploma stage right), stacking diploma-top / controls-below on 390x844 mobile.
- Radius: 8px studio buttons and controls, crisp sharp 2px archival paper edge on the certificate sheet.
- Motion: Instant smooth visual swap across all 4 certificate themes, seal emblems, and batch graduate names
- Motion: Crisp confirmation feedback upon exporting 2x PNG or saving a preset
- Imagery: 100% vector SVG & deterministic HTML5 Canvas 2D rendering (fine geometric double-rule / corner-ornament borders, scalloped metallic embossed seal crest, stylized SVG/Canvas calligraphic signatory strokes). Zero external bitmaps so Canvas PNG export never taints.

## Pages & Sections
### Meridian Design Academy — Certificate & Diploma Generator (`index.html`)
1. **Top Studio Export Bar** — Studio badge ('VellumCert Studio'), Quick Save Preset button (localStorage), 'Print Landscape PDF' button (backed by clean @media print rules hiding all chrome), and primary high-contrast 'Export 2x PNG' button.
   Layout: Compact 60px dark studio header keeping export buttons immediately visible.
2. **Left Live Editor & Batch Recipient Rail** — Organized cleanly into 3 compact control groups: (1) Certificate Copy: Issuing Academy ([ACADEMY_NAME]), Certificate Heading ('Certificate of Completion'), Recipient Name ([RECIPIENT_NAME]), Program Title ([COURSE_TITLE]), Citation Sentence, Cohort Label ([COHORT_LABEL]), Signatory ([INSTRUCTOR_NAME]), and Auto-Generate Credential ID button (`MDA-8492`); (2) Visual Craft: 4 Theme Swatch Cards (Classic Ivory Guilloche, Modern Swiss Grid, Midnight Navy Gold Foil, Botanical Sage Monograph), Embossed Seal Toggle & Style (Laurel Crest / Geometric Star / Minimal Monogram), and Accent Foil swatch; (3) Batch Graduate Queue: textarea or chip list preloaded with 4 cohort names letting the user click Prev/Next or any name to immediately update the live certificate and export individually.
   Layout: 360px scrollable control column on desktop.
3. **Right Live Proportioned Certificate Stage & 2x Canvas PNG Exporter** — Centered landscape 1.414:1 diploma sheet resting on a calm dark workbench surface showing live borders, crest emblem, wrapped recipient calligraphy/serif name, course citation, vector signatory stroke, and credential ID. Clicking 'Export 2x PNG' waits for `document.fonts.ready`, draws an exact high-resolution 2400x1700 HTML5 Canvas 2D matching the active theme, borders, seal, text, and signature, and triggers a clean `.png` download named after the recipient.
   Layout: Spacious centered preview stage with clean dimension readout ('2400 × 1700 px · 300 DPI Print Ready') and responsive full-width preview on 390x844 mobile.

## Assets
- font: Self-host @fontsource/cormorant-garamond, @fontsource/plus-jakarta-sans, and @fontsource/ibm-plex-mono via npm imports in src/main.tsx
- icon: Use lucide-react icons for Award, Download, Printer, Users, Sparkles, RefreshCw, Save, Check, ChevronLeft, and ChevronRight

## Don'ts
- Do not reference real universities, certification bodies, or course brands (no Coursera, Udemy, Harvard, MIT, AWS, Accredible, Canva).
- Do not hardcode specific calendar years in cohort dates or footers (use 'Autumn Cohort · With Distinction', 'Credential #MDA-8492').
- Do not draw external images onto Canvas—keep all borders, seals, and signatures 100% vector / Canvas 2D so 2x PNG download works cleanly offline without SecurityError.
- Do not leave @media print broken—printing must hide the dark studio chrome and output only the centered landscape certificate.
- Do not clip certificate typography on long course names or on 390x844 mobile.

---
— Prompt by VibeFather · https://vibefather.ai/t/certificate-award-diploma-generator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
