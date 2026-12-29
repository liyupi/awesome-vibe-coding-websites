# Mobile QR Member Code Brightness Card <sup>PRO</sup>

> Dark editorial glass mobile membership pass with 3D QR/barcode flip, 30s countdown ring, and scanner brightness boost.

<a href="https://vibefather.ai/components/mobile-qr-member-code-brightness-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-qr-member-code-brightness-card/211de6d6-546e-4966-bec9-b366485abec6/webp.1d2bec265b.webp" width="100%" alt="Mobile QR Member Code Brightness Card — Dark Glass Mobile Member QR Barcode Card built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/mobile-qr-member-code-brightness-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

A standalone dark-glass mobile VIP membership scan pass component staged on an uninterrupted obsidian studio canvas. Designed for hospitality lounges, private clubs, retail loyalty apps, ticketing wallets, and mobile membership web apps, it focuses entirely on tactile craft and real-world scan ergonomics. The card opens in its signature high-contrast QR matrix view at realistic mobile pass proportions, pairing editorial serif branding with a crisp 29x29 deterministic QR SVG, a smooth circular 30-second security countdown ring that deterministically rotates the token, and an instant manual refresh trigger. Tapping the segmented QR/Barcode toggle or pressing Space flips the pass along the 3D Y-axis with physical spring perspective to reveal a crisp Code-128-style linear barcode face with animated scanner beam sweep and spaced monospace serial copy. A dedicated Brightness Boost toggle simulates an OLED display ramping to peak scanner luminance: the surrounding canvas dims cleanly to near-black while the white code bay brightens with a calibrated multi-layer optical glow and live nit readout. Subtle pointer-reactive specular foil lighting, switchable metallic membership tiers, tap-to-copy serial confirmation, and soft Web Audio API tactile clicks complete the feel without external files or network requests. All interactive settings and copyable standalone React TSX code sit inside a compact bottom-right floating Controls and Code pill.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Editorial, Glass, Dark |
| Effects | 3D / WebGL, Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/mobile-qr-member-code-brightness-card.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/mobile-qr-member-code-brightness-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/mobile-qr-member-code-brightness-card?case=211de6d6-546e-4966-bec9-b366485abec6&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-qr-member-code-brightness-card/211de6d6-546e-4966-bec9-b366485abec6/shot_desktop.b8f360a4b3.webp" width="100%" alt="Mobile QR Member Code Brightness Card — Private Design Club, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Private Design Club</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/mobile-qr-member-code-brightness-card?case=211de6d6-546e-4966-bec9-b366485abec6&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Club or hospitality brand name | Solstice Atelier |
| `[MEMBER_NAME]` | Cardholder display name | Maren Lindqvist |
| `[TIER_LABEL]` | Active membership tier badge | Obsidian Key |
| `[MEMBER_CODE]` | Static member serial code | SA-8490-2741 |
| `[POINTS_BALANCE]` | Rewards points or lounge credits | 4,820 pts |

## How to use it

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/mobile-qr-member-code-brightness-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A private members' lounge: set the brand and member name to your club, use the tier badge for access levels, and link the serial code to your door scanner.
- A boutique cinema loyalty pass: rename the tier to your membership plan, swap the points balance for screening credits, and keep the barcode face for box office scanning.
- A retail rewards wallet: replace the points readout with your loyalty balance, label tiers by spend band, and embed the pass in your mobile web account page.
- A festival or event ticketing wallet: set the member code to the ticket serial, use the countdown ring for rotating entry codes, and match the tier badge to ticket types.

## FAQ

### What does the brightness boost toggle actually do on the Mobile QR Member Code Brightness Card?
The Brightness Boost toggle simulates an OLED display ramping to peak scanner luminance. The surrounding obsidian canvas dims to near-black while the white code bay brightens with a calibrated multi-layer optical glow and a live nit readout, so a phone screen held up to a scanner reads cleanly. It is a visual simulation built in CSS, not a change to the device's real screen brightness.

### How does the 30-second countdown ring and QR code refresh work on this membership pass?
The Mobile QR Member Code Brightness Card draws a circular 30-second countdown ring around the QR matrix. When the ring completes, the token rotates and a new deterministic QR SVG is generated from the member code plus a 30-second salt. A manual refresh trigger lets a member or staff member regenerate the code on demand, and the QR/Barcode toggle or the Space key flips the pass to a linear barcode face.

### Can I use the Mobile QR Member Code Brightness Card for a client loyalty app or lounge check-in?
Commercial and client use of the Mobile QR Member Code Brightness Card needs VibeFather Pro, which unlocks the full prompt and the demo source code. Pro members can drop the standalone pass component into a loyalty app, lounge check-in flow or ticketing wallet, then replace the brand, member name, tier label and serial code with real values.

### What should I change first to turn the Mobile QR Member Code Brightness Card into my club's pass?
Start with the brand name in the editorial serif header, then the member name in the pass footer, the tier badge label and the member serial code that feeds both the QR matrix and the linear barcode. The points balance and perk access tags come next, and the metallic tier presets can be switched to match your membership levels.

### Does the Mobile QR Member Code Brightness Card need a backend or network requests to work?
The Mobile QR Member Code Brightness Card runs with no backend, no server code and no external APIs. The QR and Code-128-style barcode are generated as SVG in the browser from the member code, fonts are bundled locally, and the tactile click sounds are synthesized with the Web Audio API. Build output is static files that run from any subpath.

### How do I install or reuse the Mobile QR Member Code Brightness Card UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/mobile-qr-member-code-brightness-card.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add mobile-qr-member-code-brightness-card) and replace [BRAND], [MEMBER_NAME], [TIER_LABEL] and [MEMBER_CODE] inside Claude Code, Cursor, or Codex.

### Does Mobile QR Member Code Brightness Card work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Mobile QR Member Code Brightness Card includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Mobile QR Member Code Brightness Card component free or Pro?
You can play with the live Mobile QR Member Code Brightness Card demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Mobile QR Member Code Brightness Card on VibeFather](https://vibefather.ai/components/mobile-qr-member-code-brightness-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
