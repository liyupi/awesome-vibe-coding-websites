# Mobile Expandable Ticket Stub Pass <sup>PRO</sup>

> Zero-chrome Swiss warm-paper perforated mobile ticket stub expanding into a high-contrast QR gate pass.

<a href="https://vibefather.ai/templates/mobile-expandable-ticket-stub-pass?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-expandable-ticket-stub-pass/152439de-61c1-4137-b848-580c6b068e3b/webp.6ed6af78fc.webp" width="100%" alt="Mobile Expandable Ticket Stub Pass — Swiss Perforated Mobile Ticket Stub Pass built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/mobile-expandable-ticket-stub-pass?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Mobile Expandable Ticket Stub Pass is a standalone, zero-chrome Swiss-editorial UI component crafted for cultural venues, architectural halls, transit passes, and mobile booking confirmations. Centered cleanly on a warm alabaster #F7F4EE studio canvas with zero outer navbars, hero copy, footers, or fake smartphone frames, the component renders an archival warm cotton-paper ticket card structured on a disciplined Swiss typographic grid. Crisp semicircular side punch cutouts and a dashed perforation tear-line divide the upper seat summary from the lower scannable gate pass. Opening directly in its signature expanded QR gate-pass state so every tactile detail reads immediately, the card displays an editorial event heading, venue and gate reference, structured four-cell seat matrix (Gate, Section, Row, Seat), ticket holder credentials, and a deterministic, high-contrast inline SVG QR matrix accompanied by a compact linear control barcode and serial number—strictly free of calendar years or timestamps. Tapping the perforated tear-line fold pill smoothly collapses and re-expands the lower QR stub with spring-animated height and fold physics, transitioning seamlessly between a pocketable seat summary and a ready-to-scan gate pass. A dedicated Brightness Boost toggle softly dims the surrounding alabaster stage while illuminating the QR paper well to pure radiant white for effortless gate scanning, while a tactile Add to Wallet button morphs via an elastic spring-drawn checkmark into a saved confirmation state. A single compact floating Controls and Code pill pinned strictly at the bottom-right corner with data-vf-stage-chrome lets developers switch pass modes (Concert, Rail Express, Gallery), adjust Swiss accent inks, enable optional Web Audio paper-fold chimes, and copy clean TSX and CSS snippets.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | Component, [Mobile App](../../types/mobile-app.md) |
| Style | [Editorial](../../styles/editorial.md), [Warm Paper](../../styles/warm-paper.md), [Swiss](../../styles/swiss.md) |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt with VibeFather Pro](https://vibefather.ai/templates/mobile-expandable-ticket-stub-pass?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/mobile-expandable-ticket-stub-pass?case=152439de-61c1-4137-b848-580c6b068e3b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-expandable-ticket-stub-pass/152439de-61c1-4137-b848-580c6b068e3b/shot_desktop.c0d303a0f8.webp" width="100%" alt="Mobile Expandable Ticket Stub Pass — Vespera Hall acoustic chamber pass, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Vespera Hall acoustic chamber pass</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/mobile-expandable-ticket-stub-pass?case=152439de-61c1-4137-b848-580c6b068e3b&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional venue or transit issuer name | Vespera Hall |
| `[EVENT_TITLE]` | Program or route title | Acoustic Chamber Series |
| `[VENUE_LINE]` | Hall and gate location line | North Pavilion · Gate 04 |
| `[HOLDER_NAME]` | Fictional pass holder name | Clara Lindholm |
| `[ACCENT_HEX]` | Primary Swiss ink accent hex | #D9381E |

## How to use it

1. Get the full prompt on the [template page](https://vibefather.ai/templates/mobile-expandable-ticket-stub-pass?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto) (VibeFather Pro), or read the public part in [prompt.md](prompt.md).
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

## Make it yours

- A chamber music venue: set [BRAND] to your hall, [EVENT_TITLE] to the current program, and keep the Concert preset's gate, section, row and seat cells for reserved seating.
- A regional rail operator: use the Rail Express preset, rename the four seat cells to car, zone and berth, and set [VENUE_LINE] to your platform reference.
- A gallery or museum: choose the Gallery preset, set [HOLDER_NAME] to the member name, and use the Add to Wallet button as the saved-pass confirmation at the door.
- A ticketing product team: keep the four-cell seat matrix, swap the sample serial token for your own signed payload, and export the TSX and CSS from the Controls pill.

## FAQ

### How do I add a scannable QR code to a mobile ticket pass built with AI?
The Mobile Expandable Ticket Stub Pass template renders a deterministic 25x25 inline SVG QR matrix with finder patterns and a quiet zone, generated inside the component with no external API or network call. Give the AI agent your own serial token and gate reference in the content file and the matrix updates with them. For real gate scanning, point the QR generator at your ticketing system's signed payload instead of the sample token.

### Can I use the Mobile Expandable Ticket Stub Pass for a rail or transit boarding pass?
Yes. The Mobile Expandable Ticket Stub Pass ships with three date-free presets, including Rail Express, which relabels the four-cell seat matrix as gate, car, zone and berth with an admission tier and entry status. Set [BRAND] to your operator, [EVENT_TITLE] to the route, and [VENUE_LINE] to the platform or gate line. Nothing in the card prints calendar years or timestamps, so it reads as a reusable pass.

### What does the Brightness Boost toggle do on a ticket pass at the gate?
The Brightness Boost toggle on the Mobile Expandable Ticket Stub Pass dims the surrounding alabaster stage and lifts the QR paper area to pure white so a scanner reads the code more easily in a dark venue. It is a visual contrast change inside the component, not a control of the phone's screen brightness, so pair it with a note telling holders to raise their device brightness if your gate staff need it.

### How do I change the brand, colors and pass types in the ticket stub template?
All configurable defaults live in one content file: [BRAND], [EVENT_TITLE], [VENUE_LINE], [HOLDER_NAME] and [ACCENT_HEX], plus the Concert, Rail Express and Gallery pass presets and the Swiss ink swatches. Edit those values and every label, the punch mark, the active gate badge and the perforation accent bar follow. The floating Controls and Code pill also lets you preview pass modes and accent inks before you commit them.

### Does the ticket stub component include sound effects, and are they on by default?
The Mobile Expandable Ticket Stub Pass includes optional Web Audio chimes: a paper-fold tick when the perforated stub expands or collapses, a soft click on Brightness Boost and a two-note save chime. Sound is muted by default and only starts after a user gesture, and you can turn it off entirely in the floating Controls and Code pill. Keep it off if your venue or transit operator prefers silent confirmations.

### How do I build a mobile expandable ticket stub pass website template with AI?
Copy the full prompt (Pro) from this page or run npx vibefather add mobile-expandable-ticket-stub-pass, replace [BRAND], [EVENT_TITLE], [VENUE_LINE] and [HOLDER_NAME] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Mobile Expandable Ticket Stub Pass website template demo?
The Vespera Hall acoustic chamber pass case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Mobile Expandable Ticket Stub Pass website template use?
Mobile Expandable Ticket Stub Pass is a single-page website template tailored for bookings & reservations and showcasing work, built with React, Tailwind CSS and Motion and micro-interactions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Is the Mobile Expandable Ticket Stub Pass website template free to use?
Mobile Expandable Ticket Stub Pass is a Pro website template: the brief, stack and variables are public, and the full prompt, the source code of the live demo and a commercial license come with VibeFather Pro. Its DESIGN.md is free for personal projects.

### Does the Mobile Expandable Ticket Stub Pass website template work on mobile?
Yes. Every Mobile Expandable Ticket Stub Pass build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Mobile Expandable Ticket Stub Pass on VibeFather](https://vibefather.ai/templates/mobile-expandable-ticket-stub-pass?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
