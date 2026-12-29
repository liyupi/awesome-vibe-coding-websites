# Mobile Elastic Toggle Switch Pack

> Zero-chrome frosted mobile settings card with four elastic spring toggle switches and Web Audio clicks.

<a href="https://vibefather.ai/components/mobile-elastic-toggle-switch-pack?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-elastic-toggle-switch-pack/89d6bdd2-688f-4104-b5ef-3b6000368db5/webp.d1a8ac6424.webp" width="100%" alt="Mobile Elastic Toggle Switch Pack — Zero-Chrome Frosted Mobile Toggle Switch Pack built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/mobile-elastic-toggle-switch-pack?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Mobile Elastic Toggle Switch Pack is a standalone, zero-chrome tactile switch collection engineered for modern mobile settings sheets, smart-device companion apps, and frosted daylight design systems. Centered cleanly on a bright architectural studio canvas (#F5F7FA) with zero outer navigation bars, marketing copy, page footers, or fake smartphone hardware bezels, the component presents one realistic frosted-glass mobile preferences card framed by precision 1px borders and layered specular highlights. Inside the card sit four distinct, deeply tactile spring-physics toggle controls styled with authentic product preference copy rather than synthetic test labels: a refractive liquid-glass pill switch with specular crescent sheen and elastic thumb stretch on press; a machined mechanical detent rail featuring engraved micro-notches, tactile snap kinematics, and a crisp hardware indicator LED; a smooth celestial sun-to-moon SVG icon morph switch that crossfades from warm daylight amber to twilight indigo; and an asynchronous loading-spinner commit toggle that gracefully locks while spinning a dual-arc loader before snapping into its confirmed synced state. Every switch triggers subtle, code-synthesized Web Audio mechanical clicks and soft confirmation detents after the first pointer gesture, paired with an unobtrusive mute toggle in the card header and full keyboard accessibility with prefers-reduced-motion support. A single compact floating Controls and Code pill pinned strictly at the bottom-right corner with data-vf-stage-chrome lets engineers switch spring physics presets, adjust async latency, audition accent hues, toggle sound, or copy clean reusable TSX and CSS snippets.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Glass, Frosted Daylight Product, Minimal |
| Effects | Micro-interactions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + motion + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/mobile-elastic-toggle-switch-pack.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/mobile-elastic-toggle-switch-pack?case=89d6bdd2-688f-4104-b5ef-3b6000368db5&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-elastic-toggle-switch-pack/89d6bdd2-688f-4104-b5ef-3b6000368db5/shot_desktop.bc11a31251.webp" width="100%" alt="Mobile Elastic Toggle Switch Pack — Looma Home room controls, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Looma Home room controls</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/mobile-elastic-toggle-switch-pack?case=89d6bdd2-688f-4104-b5ef-3b6000368db5&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Invented companion app brand | Looma Home |
| `[CARD_TITLE]` | Mobile settings card title | Studio Preferences |
| `[DEVICE_LABEL]` | Active device subtitle | Desk Sensor · Living Room |
| `[SYNC_STATUS]` | Async toggle initial status label | Cloud Sync Ready |

## How to use it

1. Install directly with `npx shadcn@latest add https://vibefather.ai/r/mobile-elastic-toggle-switch-pack.json`, or copy [prompt.md](prompt.md) / run `npx vibefather add mobile-elastic-toggle-switch-pack`.
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A smart-home companion app: set the brand to your product, rename the four rows to lighting, climate, security and sync, and point the async toggle at your real API.
- A design-system team: keep the four switches as a reference library, relabel the rows with your component names and copy the React and CSS snippets into your own project.
- A hardware startup showing a device companion: set the device label to your sensor and room, and use the mechanical detent row for a relay or power control.
- A studio portfolio piece: set the card title to your project name, keep the mixed active state and add the floating controls to let visitors try each spring preset.

## FAQ

### How do I change the brand name, card title and device label in the Mobile Elastic Toggle Switch Pack?
The Mobile Elastic Toggle Switch Pack keeps its defaults in one content file: the invented companion app brand (Looma Home), the card title (Studio Preferences), the device subtitle (Desk Sensor · Living Room) and the async status caption (Cloud Sync Ready). Replace those four values and rewrite the preference row labels and helper copy to match your product, keeping the same length and tone so the four rows stay balanced inside the 396px card.

### What do the four toggle switches in the pack actually do, and how are they different?
The Mobile Elastic Toggle Switch Pack contains four distinct controls: a refractive liquid-glass pill with a specular sheen and elastic thumb stretch, a machined detent rail with engraved micro-notches and an indicator LED, a sun-to-moon icon morph switch that crossfades from amber to twilight indigo, and an async commit toggle that locks while a dual-arc spinner runs before confirming. All four open in a mixed active state on the frosted settings card.

### Where does the click sound come from, and can I turn it off?
The Mobile Elastic Toggle Switch Pack synthesizes its clicks in code with the Web Audio API, so there are no audio files to host or load. Each switch has its own tone, from a soft liquid pop to a mechanical detent click and a warm chime. Sound starts only after your first pointer or key gesture, and the mute button in the card header turns it off.

### Can I adjust the spring feel and the async loading delay of the switches?
The floating Controls and Code pill in the bottom-right corner lets you switch between three spring physics presets. Crisp uses stiffness 520 and damping 30, Bouncy uses stiffness 420 and damping 19, and Weighted uses stiffness 320 and damping 34. The same pill adjusts the async commit latency, which defaults to 780ms, and lets you audition accent hues and copy reusable React and CSS snippets.

### Is the Mobile Elastic Toggle Switch Pack free to use, and what does the prompt include?
The Mobile Elastic Toggle Switch Pack prompt and its DESIGN.md are free for personal, non-commercial use under CC BY-NC 4.0. Commercial or client work needs Pro, which also covers the source code of the demo. The page shows the brief, stack and variables publicly, and the prompt asks for one frosted settings card, four spring switches, Web Audio clicks and reduced-motion support.

### How do I install or reuse the Mobile Elastic Toggle Switch Pack UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/mobile-elastic-toggle-switch-pack.json for direct React + Tailwind integration, or copy the prompt (npx vibefather add mobile-elastic-toggle-switch-pack) and replace [BRAND], [CARD_TITLE], [DEVICE_LABEL] and [SYNC_STATUS] inside Claude Code, Cursor, or Codex.

### Does Mobile Elastic Toggle Switch Pack work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Mobile Elastic Toggle Switch Pack includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Can I use Mobile Elastic Toggle Switch Pack in personal and commercial projects?
Mobile Elastic Toggle Switch Pack's live demo, prompt, DESIGN.md, and shadcn Registry endpoint are free for personal non-commercial projects under CC BY-NC 4.0. Commercial apps and client delivery require VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Mobile Elastic Toggle Switch Pack on VibeFather](https://vibefather.ai/components/mobile-elastic-toggle-switch-pack?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
