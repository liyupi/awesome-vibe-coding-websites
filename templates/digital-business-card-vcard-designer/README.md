# Digital Business Card Vcard Designer

> Offline digital business card studio with live QR code, 3D card flip, .vcf contact download, and 2x PNG.

<a href="https://vibefather.ai/templates/digital-business-card-vcard-designer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/digital-business-card-vcard-designer/12e19e0c-8526-41e4-922f-d4447f80f4af/webp.2bb91deded.webp" width="100%" alt="Digital Business Card Vcard Designer — Offline Digital Business Card &amp; vCard Studio built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/digital-business-card-vcard-designer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Digital Business Card Vcard Designer is an offline visual-asset workstation built for freelancers, founders, consultants, and independent creatives who want a tactile digital calling card and instant scannable contact file without paying for a monthly SaaS link tree. Opening immediately into a split workbench above the fold, the left control rail edits full name, role, studio name, email, phone, website, bio note, monogram mark, and accent color while the right stage displays a crisp interactive front-and-back card with smooth 3D flip toggle and realistic lighting sheen. Creators can switch between four curated physical card finishes—Matte Obsidian, Brushed Titanium, Swiss Cotton Paper, and Deep Pine Linen—while a pure TypeScript QR Code engine encodes the live contact URL and vCard fields into a sharp inline SVG matrix on the reverse face. One click downloads a standards-compliant RFC 6350 .vcf file ready to import directly into iOS, Android, or macOS Contacts, and another exports matching front and back 2x high-DPI PNG images rendered offline via non-tainting HTML5 Canvas 2D. Saved card profiles persist smoothly in localStorage for switching between client hats. Built with Vite, React, TypeScript, Tailwind CSS, and self-hosted Space Grotesk, Plus Jakarta Sans, and JetBrains Mono fonts, every control runs completely client-side.

| | |
|---|---|
| Category | [Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) |
| Site type | [Visual Generator](../../types/visual-asset.md), [Personal Site](../../types/personal.md) |
| Style | [Minimal](../../styles/minimal.md), [Luxury](../../styles/luxury.md), [Swiss](../../styles/swiss.md) |
| Effects | Micro-interactions, 3D / WebGL |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/gemini.svg" width="13" height="13" alt=""> [Gemini 4 Neon](../../models/gemini-4-neon.md) in Antigravity |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/digital-business-card-vcard-designer?case=12e19e0c-8526-41e4-922f-d4447f80f4af&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/digital-business-card-vcard-designer/12e19e0c-8526-41e4-922f-d4447f80f4af/shot_desktop.7721c16c7d.webp" width="100%" alt="Digital Business Card Vcard Designer — Maren Lind — Industrial Design Partner, built by Gemini 4 Neon in Antigravity"></a><br>
<b>Maren Lind — Industrial Design Partner</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/gemini.svg" width="12" height="12" alt="">&nbsp;Gemini 4 Neon in Antigravity · <a href="https://vibefather.ai/templates/digital-business-card-vcard-designer?case=12e19e0c-8526-41e4-922f-d4447f80f4af&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[PERSON_NAME]` | Cardholder full name | Maren Lind |
| `[ROLE_TITLE]` | Role or specialty | Founding Industrial Designer |
| `[STUDIO_NAME]` | Studio or company name | Korsholm Atelier |
| `[EMAIL]` | Contact email | maren@korsholmatelier.com |
| `[CITY]` | Base city | Copenhagen, DK |

## How to use it

1. Copy [prompt.md](prompt.md), or run `npx vibefather add digital-business-card-vcard-designer` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A freelance consultant: set the name, role and studio fields to your practice, choose Brushed Titanium, and point the QR payload at your booking page.
- A startup founder raising money: use Swiss Cotton Paper, put the company URL behind the QR code, and export 2x PNGs for the deck.
- A job seeker: switch the QR payload to embedded MECARD contact, save one profile per target role, and hand out the .vcf after interviews.
- A design studio partner: set the monogram to your mark, pick Deep Pine Linen, and save a preset per partner so each card keeps its own contact details.

## FAQ

### How does the Digital Business Card Vcard Designer generate a real .vcf contact file?
The Digital Business Card Vcard Designer builds a standards-compliant RFC 6350 vCard from the name, role, studio, email, phone, website, location and bio you enter, then offers a Download .vcf button in the action bar and under the card. The file imports straight into iOS, Android or macOS Contacts. A collapsible inspector shows the raw BEGIN:VCARD to END:VCARD text, and Copy vCard Text gives you the same payload for pasting elsewhere.

### Can I export the card as images for a pitch deck or email signature?
Yes. The Digital Business Card Vcard Designer exports matching front and back 2x high-DPI PNG images rendered offline through HTML5 Canvas 2D. Because the fonts are self-hosted and no cross-origin images load, the canvas is not tainted and the export works without a server. Use Export 2x PNG in the top bar, or Export Front 2x PNG and Export Back 2x PNG beneath the card stage.

### What do the four card finishes and accent colors change?
The Digital Business Card Vcard Designer ships four material finishes: Matte Obsidian, Brushed Titanium, Swiss Cotton Paper and Deep Pine Linen. Each swaps the card surface, grain and foil gradient with a crossfade. Five accent foil swatches recolor the monogram and detail lines, and Corner Style toggles between rounded and sharp architectural corners. All of it is procedural vector and canvas work, so no image files need replacing.

### Is the QR code on the back of the card generated locally or fetched from an API?
The QR code is generated locally by a pure TypeScript encoder that turns the live contact URL or embedded MECARD payload into a crisp inline SVG matrix on the card's reverse face. Nothing is fetched from an external QR service, so the card keeps working offline. A QR Payload toggle in the left rail switches between encoding your website URL and embedding the full contact details.

### How do I save several card versions for different clients or roles?
The Digital Business Card Vcard Designer keeps saved card profiles in localStorage and lists them in a Saved Card Presets switcher in the top action bar. Edit the identity fields, finish, accent and monogram, save the profile, then switch between them when you change client hats. Each profile keeps its own card faces, QR payload and .vcf output, and everything stays in the browser.

### How do I build a digital business card vcard designer website template with AI?
Copy the prompt from this page or run npx vibefather add digital-business-card-vcard-designer, replace [PERSON_NAME], [ROLE_TITLE], [STUDIO_NAME] and [EMAIL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Digital Business Card Vcard Designer website template demo?
The Maren Lind — Industrial Design Partner case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Digital Business Card Vcard Designer website template use?
Digital Business Card Vcard Designer is a single-page website template tailored for personal branding and lead generation, built with React and Tailwind CSS and micro-interactions and 3d / webgl. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Digital Business Card Vcard Designer website template for a client or a business?
The Digital Business Card Vcard Designer website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Digital Business Card Vcard Designer website template work on mobile?
Yes. Every Digital Business Card Vcard Designer build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) · [Digital Business Card Vcard Designer on VibeFather](https://vibefather.ai/templates/digital-business-card-vcard-designer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
