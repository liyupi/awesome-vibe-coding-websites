# Mobile Stories Tap Hold Progress Viewer <sup>PRO</sup>

> Zero-chrome vertical mobile stories viewer with 60fps segmented progress bars, tap-hold chrome fade, and reaction bursts.

<a href="https://vibefather.ai/components/mobile-stories-tap-hold-progress-viewer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/mobile-stories-tap-hold-progress-viewer/ddf16c0e-492e-478b-a2ba-52011d263621/webp.6e4bc346fb.webp" width="100%" alt="Mobile Stories Tap Hold Progress Viewer — Vertical Mobile Stories Progress Viewer UI built by GPT-6.3 Astra"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/mobile-stories-tap-hold-progress-viewer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Mobile Stories Tap Hold Progress Viewer is a standalone vertical media UI component crafted for editorial digests, product launches, creator feeds, and interactive mobile storytelling on the web. Centered on a deep obsidian dark studio canvas with zero surrounding page headers, navigation chrome, or marketing clutter, the component frames a crisp nine-by-sixteen glass-rimmed story card floating over a subtle color-matched ambient glow. Across the upper edge run four buttery sixty-frames-per-second segmented progress bars driven by requestAnimationFrame timing so playback remains razor-smooth and pauses on the exact frame whenever the viewer presses and holds anywhere on the card. Holding past the tactile gesture threshold seamlessly fades every overlay control away while gently breathing the underlying artwork forward for an unobstructed look; short taps along the left or right thirds snap backward or forward through four original code-drawn editorial slides rich with multi-stop mesh gradients, luminous vector geometry, and floating detail chips. Anchored inside the lower glass tray sits a compact quick-note composer and four tactile reaction triggers that launch buoyant, sine-curved emoji and glyph particle bursts with optional synthesized Web Audio pops. Every story headline, channel identity, slide duration, and visual palette lives inside a single structured content module, while a minimal bottom-right Controls and Code pill lets developers adjust slide timing, scrub across chapters, toggle sound feedback, and copy the standalone React and Tailwind component.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Dark, Dynamic Tonal Pill UI, Glass |
| Effects | Micro-interactions, Page Transitions, Tactile Sound |
| Stack | Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/mobile-stories-tap-hold-progress-viewer.json` |
| Built with | <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="13" height="13" alt=""></picture> [GPT-6.3 Astra](../../models/gpt-6-3-astra.md) in Codex |
| Access | Pro — brief, stack and variables are public; [full prompt & source with VibeFather Pro](https://vibefather.ai/components/mobile-stories-tap-hold-progress-viewer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-access) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/mobile-stories-tap-hold-progress-viewer?case=ddf16c0e-492e-478b-a2ba-52011d263621&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/mobile-stories-tap-hold-progress-viewer/ddf16c0e-492e-478b-a2ba-52011d263621/shot_desktop.e451ce0b84.webp" width="100%" alt="Mobile Stories Tap Hold Progress Viewer — Solstice Visual Dispatch, built by GPT-6.3 Astra in Codex"></a><br>
<b>Solstice Visual Dispatch</b><br>
<sub>Built by <picture><source media="(prefers-color-scheme: dark)" srcset="https://vibefather.ai/icons/tools-dark/chatgpt.svg"><img src="https://vibefather.ai/icons/tools/chatgpt.svg" width="12" height="12" alt=""></picture>&nbsp;GPT-6.3 Astra in Codex · <a href="https://vibefather.ai/components/mobile-stories-tap-hold-progress-viewer?case=ddf16c0e-492e-478b-a2ba-52011d263621&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Fictional studio brand label | Solstice Frame |
| `[CHANNEL_NAME]` | Story publisher handle displayed in card header | Solstice Journal |
| `[STORY_ONE_TITLE]` | First editorial story slide headline | Twilight Canopy |
| `[STORY_TWO_TITLE]` | Second editorial story slide headline | Glass Prism Study |
| `[STORY_THREE_TITLE]` | Third editorial story slide headline | Crimson Meridian |

## How to use it

1. Install via your Pro `@vibefather` shadcn Registry or get the full prompt on the [component page](https://vibefather.ai/components/mobile-stories-tap-hold-progress-viewer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-howto).
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A magazine or newsletter publisher: set the channel handle to your masthead, replace the three story titles with this week's features and point the quick-note composer at your inbox.
- A product launch team: rewrite the four slides as feature beats with your own palettes and durations, then let visitors react to each reveal inside the frosted bottom bar.
- A creator building a portfolio reel: use the four code-drawn slides as project highlights, keep the tap and hold controls, and export the component into your own site.
- An agency pitching vertical campaigns: rebrand the studio canvas and channel emblem per client, scrub the chapter timing in the Controls pill during a live review.

## FAQ

### How do tap, hold and swipe gestures work in the Mobile Stories Tap Hold Progress Viewer?
The Mobile Stories Tap Hold Progress Viewer uses one pointer gesture model. A short tap on the left or right third of the nine-by-sixteen card steps backward or forward through the four slides, and a press held past the gesture threshold freezes playback and fades the overlay controls away while the artwork breathes forward. Keyboard arrows, Space and the number keys mirror the same navigation for desktop testing.

### How do I swap the four story slides and their headlines for my own content?
Every headline, channel name, slide duration and tonal palette in the Mobile Stories Tap Hold Progress Viewer lives in a single structured content module. Set the brand label, the channel handle and the three story titles, then rewrite the closing chapter and the slide artwork parameters to match. Because the component reads only from that module, you can change copy and timing without touching the viewer itself.

### Can I use the Mobile Stories Tap Hold Progress Viewer for a client project or a paid product launch?
Commercial and client use of the Mobile Stories Tap Hold Progress Viewer requires a VibeFather Pro membership, which is also what unlocks the full prompt and the demo source code. The publicly visible brief, stack and variables stay readable for anyone. Free templates and every DESIGN.md on VibeFather are licensed for personal, non-commercial work only.

### Does the reaction bar and sound feedback work without any backend or video files?
The Mobile Stories Tap Hold Progress Viewer runs as static files with no backend, server code or external APIs. The four slides are code-drawn gradient and vector artwork rather than video, the reaction bar launches floating particle bursts, and the soft ticks and harmonic pops are synthesized in the browser with Web Audio after the first user gesture. Sound can be toggled off in the Controls pill.

### How do I add the Mobile Stories Tap Hold Progress Viewer to my own project?
You can pull the template into a project with the command npx vibefather add mobile-stories-tap-hold-progress-viewer, or open the Code pill in the bottom-right corner of the demo to copy the standalone React and Tailwind CSS component. The viewer renders on a dark studio canvas with no page chrome, so it drops into an existing app as a single centered card.

### How do I install or reuse the Mobile Stories Tap Hold Progress Viewer UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/mobile-stories-tap-hold-progress-viewer.json for direct React + Tailwind integration, or copy the full Pro prompt (npx vibefather add mobile-stories-tap-hold-progress-viewer) and replace [BRAND], [CHANNEL_NAME], [STORY_ONE_TITLE] and [STORY_TWO_TITLE] inside Claude Code, Cursor, or Codex.

### Does Mobile Stories Tap Hold Progress Viewer work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Mobile Stories Tap Hold Progress Viewer includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Is the Mobile Stories Tap Hold Progress Viewer component free or Pro?
You can play with the live Mobile Stories Tap Hold Progress Viewer demo and copy its DESIGN.md for free. The complete prompt, downloadable source code, private shadcn Registry access, and commercial client-delivery license come with VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Mobile Stories Tap Hold Progress Viewer on VibeFather](https://vibefather.ai/components/mobile-stories-tap-hold-progress-viewer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
