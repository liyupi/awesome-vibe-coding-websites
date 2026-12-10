# Digital Business Card Vcard Designer

> Offline digital business card studio with live QR code, 3D card flip, .vcf contact download, and 2x PNG.

<a href="https://vibefather.ai/templates/digital-business-card-vcard-designer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/digital-business-card-vcard-designer/12e19e0c-8526-41e4-922f-d4447f80f4af/webp.2bb91deded.webp" width="100%" alt="Digital Business Card Vcard Designer — Offline Digital Business Card &amp; vCard Studio built by Gemini 4 Neon"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/digital-business-card-vcard-designer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文译文](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md)

Digital Business Card Vcard Designer is an offline visual-asset workstation built for freelancers, founders, consultants, and independent creatives who want a tactile digital calling card and instant scannable contact file without paying for a monthly SaaS link tree. Opening immediately into a split workbench above the fold, the left control rail edits full name, role, studio name, email, phone, website, bio note, monogram mark, and accent color while the right stage displays a crisp interactive front-and-back card with smooth 3D flip toggle and realistic lighting sheen. Creators can switch between four curated physical card finishes—Matte Obsidian, Brushed Titanium, Swiss Cotton Paper, and Deep Pine Linen—while a pure TypeScript QR Code engine encodes the live contact URL and vCard fields into a sharp inline SVG matrix on the reverse face. One click downloads a standards-compliant RFC 6350 .vcf file ready to import directly into iOS, Android, or macOS Contacts, and another exports matching front and back 2x high-DPI PNG images rendered offline via non-tainting HTML5 Canvas 2D. Saved card profiles persist smoothly in localStorage for switching between client hats. Built with Vite, React, TypeScript, Tailwind CSS, and self-hosted Space Grotesk, Plus Jakarta Sans, and JetBrains Mono fonts, every control runs completely client-side.

| | |
|---|---|
| Category | [Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) |
| Site type | [Personal Site](../../types/personal.md), [Visual Generator](../../types/visual-asset.md) |
| Style | [Luxury](../../styles/luxury.md), [Minimal](../../styles/minimal.md), [Swiss](../../styles/swiss.md) |
| Effects | 3D / WebGL, Micro-interactions |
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

- A freelance consultant: set [PERSON_NAME] and [ROLE_TITLE] to your own, swap the bio line for your specialty, and pick the foil swatch that matches your logo.
- A startup founder: set [STUDIO_NAME] to your company, change the QR payload to your website URL, and save one profile per venture in localStorage.
- A wedding or event planner: use the Swiss Cotton Paper finish, add your booking email to [EMAIL], and export 2x PNGs for printed place cards.
- A job seeker: set [ROLE_TITLE] to the role you want, keep the embedded MECARD QR payload, and download the .vcf to attach to applications.

## FAQ

### How does the Digital Business Card Vcard Designer make a scannable QR code without an internet connection?
The Digital Business Card Vcard Designer generates the QR matrix locally in TypeScript and draws it as an inline SVG on the back of the card. There is no call to an external QR image service, so the code renders offline and stays sharp at any size. You choose whether the payload is your website URL or an embedded MECARD contact, and the matrix updates as you type.

### Can I download a real contact file that imports into iPhone or Android contacts?
Yes. The Digital Business Card Vcard Designer exports a standards-compliant RFC 6350 .vcf file with one click, built from the name, role, studio, email, phone, website, location and bio you enter in the left rail. The file imports directly into iOS, Android or macOS Contacts. A collapsible inspector shows the raw BEGIN:VCARD text so you can check the fields before saving.

### What are the four card finishes and can I change the accent color?
The Digital Business Card Vcard Designer includes four material finishes: Matte Obsidian, Brushed Titanium, Swiss Cotton Paper and Deep Pine Linen. Each crossfades instantly on the 3D card stage. You also get five accent foil swatches, a rounded or sharp architectural corner style, and a monogram initials override, so the front and back faces match your own branding rather than the default Maren Lind card.

### Is the Digital Business Card Vcard Designer free to use for my own personal card?
The Digital Business Card Vcard Designer is a free template. Its prompt and DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0, so you can build and run your own card without paying. Commercial use, client work and the demo source code require a VibeFather Pro license. The template runs entirely in the browser with no backend or monthly subscription.

### How do I export the front and back of the card as high-resolution images?
The Digital Business Card Vcard Designer renders both faces to 2x high-DPI PNG images through HTML5 Canvas 2D, offline and without tainting the canvas. Use Export Front 2x PNG and Export Back 2x PNG under the card stage, or the Export 2x PNG button in the top action bar. The fonts are self-hosted, so the exported images keep the same typography as the live card.

### How do I build a digital business card vcard designer website template with AI?
Copy the prompt from this page or run npx vibefather add digital-business-card-vcard-designer, replace [PERSON_NAME], [ROLE_TITLE], [STUDIO_NAME] and [EMAIL] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Digital Business Card Vcard Designer website template demo?
The Maren Lind — Industrial Design Partner case was built by Gemini 4 Neon in Antigravity. Each build used the published prompt with nothing added.

### What tech stack and pages does the Digital Business Card Vcard Designer website template use?
Digital Business Card Vcard Designer is a single-page website template tailored for personal branding and lead generation, built with Tailwind CSS and React and 3d / webgl and micro-interactions. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Digital Business Card Vcard Designer website template for a client or a business?
The Digital Business Card Vcard Designer website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Digital Business Card Vcard Designer website template work on mobile?
Yes. Every Digital Business Card Vcard Designer build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More Portfolios, Studios & Blogs](../../README.md#portfolios-studios--blogs) · [Digital Business Card Vcard Designer on VibeFather](https://vibefather.ai/templates/digital-business-card-vcard-designer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
