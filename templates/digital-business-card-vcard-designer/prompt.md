# Digital Business Card Vcard Designer

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A sleek, practical offline digital business card and RFC 6350 vCard (.vcf) studio featuring a split editor, interactive 3D front/back flippable card stage, 4 tactile material finishes, real pure-TypeScript SVG QR matrix generation, genuine .vcf download, non-tainting HTML5 Canvas 2x PNG export, and localStorage saved card profiles.

- Audience: Freelancers, studio partners, founders, and job seekers who want a designer-grade digital business card, scannable QR code, and downloadable .vcf contact card.
- Goal: Let anyone personalize, flip, share, and export both a real .vcf file and crisp 2x front/back PNG graphics completely offline in seconds.
- Tone: Refined stationery & industrial craft—clean tactile surfaces, razor-sharp typography, and zero bloat.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist`. No backend, no server code, no external APIs.
- Setup:
  - npm install

## Variables
- [PERSON_NAME] — Cardholder full name (default: "Maren Lind"). Invented professional name printed on front face
- [ROLE_TITLE] — Role or specialty (default: "Founding Industrial Designer"). Concise job title
- [STUDIO_NAME] — Studio or company name (default: "Korsholm Atelier"). Invented company or studio name
- [EMAIL] — Contact email (default: "maren@korsholmatelier.com"). Fictional contact email included in .vcf
- [CITY] — Base city (default: "Copenhagen, DK"). City printed on card footer
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/digital-business-card-vcard-designer in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- desk-slate `#F3F2EE` — Warm gallery workbench backdrop
- panel-pure `#FFFFFF` — Crisp left control rail & action toolbar
- obsidian-card `#141518` — Default Matte Obsidian card surface
- brass-foil `#C6A15B` — Warm metallic foil accent & active rings
- ink-primary `#111317` — Primary UI typography
- hairline-gray `#E3E1DA` — Fine 1px panel dividers

### Typography
- Cardholder name, monogram & studio title: Space Grotesk (OFL), weights 500/600/700
- Editor controls & card role copy: Plus Jakarta Sans (OFL), weights 400/500/600
- Phone numbers, URLs, vCard preview & QR telemetry: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Full-viewport split studio above the fold on 1440x900 desktop (370px left control column + spacious right 3D card workbench), stacking card-first on 390x844 mobile.
- Radius: 14px realistic physical card corners, 8px studio inputs and buttons.
- Motion: Smooth 3D Y-axis card flip (rotateY 180deg with preserve-3d and backface-visibility) plus subtle pointer tilt sheen on hover
- Motion: Instant material finish crossfade across Obsidian, Brushed Titanium, Swiss Cotton, and Deep Pine Linen
- Imagery: 100% vector & procedural HTML5 Canvas 2D: realistic tactile card grain/foil gradients, live generated SVG QR matrix (pure TypeScript QR encoder or deterministic clean Reed-Solomon matrix), and clean geometric monogram emblems. Zero external images.

## Pages & Sections
### Maren Lind — Digital Business Card & vCard Designer (`index.html`)
1. **Top Compact Studio Action Bar** — Studio wordmark ('FolioCard Studio'), quick Front / Back Flip toggle, Saved Card Presets switcher (stored in localStorage), 'Download .vcf' primary button, and 'Export 2x PNG' button.
   Layout: 60px hairline-bordered header keeping all export actions immediately accessible.
2. **Left Contact & Material Customizer Rail** — Compact tabbed/grouped controls: (1) Identity: Full Name ([PERSON_NAME]), Role ([ROLE_TITLE]), Company ([STUDIO_NAME]), Email ([EMAIL]), Phone (`+45 31 44 80 12`), Website (`korsholmatelier.com`), Location ([CITY]), Short Bio Line; (2) Finish & Craft: 4 material cards (Matte Obsidian, Brushed Titanium, Swiss Cotton Paper, Deep Pine Linen), 5 Accent Foil Swatches, Corner Style (Rounded vs Sharp Architectural), and Monogram Initials override; (3) QR Payload toggle (Website URL vs Embedded MECARD Contact).
   Layout: 370px scrollable left editor rail with instant zero-latency updates.
3. **Right Interactive 3D Card Stage & Live vCard Inspector** — Centered 3.5x2-proportioned physical business card resting on a subtle dotted architectural mat with Front/Back flip animation, subtle mouse-parallax sheen, crisp typography on front, and live generated SVG QR matrix + scan prompt + monogram on back. Beneath the card: quick export buttons ('Download .vcf Contact', 'Export Front 2x PNG', 'Export Back 2x PNG', 'Copy vCard Text') plus a collapsible raw `BEGIN:VCARD ... END:VCARD` inspector proving standards-compliant RFC 6350 formatting (zero calendar years).
   Layout: Spacious centered stage with clean responsive scaling on 390x844 mobile.

## Assets
- font: Self-host @fontsource/space-grotesk, @fontsource/plus-jakarta-sans, and @fontsource/jetbrains-mono via npm imports in src/main.tsx
- icon: Use lucide-react icons for Download, RotateCw, QrCode, Copy, Check, Save, Trash2, Mail, Phone, Globe, and MapPin

## Don'ts
- Do not mention real digital business card brands (no Popl, HiHello, Linq, Blinq).
- Do not fetch QR codes from any external API (no api.qrserver.com or chart.googleapis.com); generate a clean scannable QR code matrix locally in TypeScript.
- Do not load external fonts or cross-origin images that could taint Canvas PNG export.
- Do not display specific calendar years anywhere on starter cards or footers.
- Do not break the Front/Back 3D flip readability in Safari/Chromium—set explicit backface-visibility: hidden on both faces.

---
— Prompt by VibeFather · https://vibefather.ai/t/digital-business-card-vcard-designer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
