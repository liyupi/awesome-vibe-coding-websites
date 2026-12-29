# Fluid Segmented Tab Switcher

> Pure obsidian stage for a velocity-spring liquid-pill tab switcher with optical rim refraction and click SFX.

<a href="https://vibefather.ai/components/fluid-segmented-tab-switcher?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/fluid-segmented-tab-switcher/af51c4c2-0f69-4956-a070-d1deec87568a/webp.ffa910390e.webp" width="100%" alt="Fluid Segmented Tab Switcher — Liquid Pill Segmented Tab Switcher UI built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/components/fluid-segmented-tab-switcher?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Fluid Segmented Tab Switcher is a pure-stage atomic UI component studio centered on a single sculptural liquid-pill segmented navigation control resting on a deep pitch obsidian canvas. Crafted for frontend engineers, developer-tool teams, and design-system builders seeking tactile mode switching without pulling in bloated animation suites, the initial viewport strips away every permanent navbar, open preset bar, open code strip, and footer so the generously scaled floating capsule owns the full composition on both desktop and mobile screens. Switching across four invented workspace views—Canvas, Motion, Tokens, and Ship—drives a real-time Hooke's-law spring physics integrator that stretches the sliding mercury-glass highlight capsule in proportion to horizontal velocity, glides smoothly into subtle elastic overshoot, and settles with a crisp physical detent. Along the top bezel of the recessed obsidian track, an optical hairline specular rim tracks both the moving capsule and pointer hover position, creating machined dark-glass depth without noisy neon clutter. Each tab pairs smooth icon-and-label morphing with a compact synchronized micro-status pill nestled right inside the floating unit, updating live mode telemetry and color-keyed status pulses instantaneously alongside soft, pitch-stepped Web Audio mechanical clicks gated strictly behind the first user gesture. A single compact floating translucent pill tucked in the bottom-right corner keeps Controls and Code collapsed by default; opening Controls reveals one unified four-finish switcher, live spring stiffness, damping, and overshoot sliders, and an audio toggle, while opening Code slides out a syntax-highlighted drawer with one-click Copy TSX for the cleanly isolated React and Tailwind component.

| | |
|---|---|
| Asset kind | [Standalone UI Component](../README.md) |
| Style | Dark, Minimal, Glass |
| Effects | Micro-interactions, Page Transitions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react |
| shadcn CLI | `npx shadcn@latest add https://vibefather.ai/r/fluid-segmented-tab-switcher.json` |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/components/fluid-segmented-tab-switcher?case=af51c4c2-0f69-4956-a070-d1deec87568a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/fluid-segmented-tab-switcher/af51c4c2-0f69-4956-a070-d1deec87568a/shot_desktop.fcdadd5e8a.webp" width="100%" alt="Fluid Segmented Tab Switcher — Design engineering IDE, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Design engineering IDE</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/components/fluid-segmented-tab-switcher?case=af51c4c2-0f69-4956-a070-d1deec87568a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
</td>
</tr>
</table>

## Variables

Replace these in the prompt with your own values; everything else stays as written.

| Variable | What it is | In the demo |
|---|---|---|
| `[BRAND]` | Studio / Tool Brand Name | Nocturne Craft |
| `[CANVAS_STATUS]` | Canvas Mode Micro-Status | 60 fps · 4 artboards |
| `[MOTION_STATUS]` | Motion Mode Micro-Status | Spring 320 / 24 |
| `[TOKENS_STATUS]` | Tokens Mode Micro-Status | 48 tokens synced |
| `[SHIP_STATUS]` | Ship Mode Micro-Status | Ready · dist clean |
| `[AUDIENCE]` | Target Builder Audience | Frontend engineers and design systems teams |

## How to use it

1. Install directly with `npx shadcn@latest add https://vibefather.ai/r/fluid-segmented-tab-switcher.json`, or copy [prompt.md](prompt.md) / run `npx vibefather add fluid-segmented-tab-switcher`.
2. Replace the `[VARIABLES]` with your own brand, labels and palette.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent to adapt to React, Vue, Svelte or plain HTML. [DESIGN.md](DESIGN.md) holds the standalone tokens.

## Make it yours

- A developer-tool dashboard: set [BRAND] to your product name and rewrite the four tab labels and status strings for your own views, such as Build, Deploy and Logs.
- A design-system showcase page: keep the four finishes and spring sliders visible so visitors can try each dark and light surface before copying the component.
- A portfolio case study: replace the workspace tabs with project stages and use the micro-status pill to show a short result line for each stage.
- A launch page for a motion library: set the audience variable to your readers and point the status pill text at your own feature names.

## FAQ

### How do I add the Fluid Segmented Tab Switcher to my own React project?
The Fluid Segmented Tab Switcher is built so the switcher itself is isolated from the demo controls. Open the Code drawer in the bottom-right corner and use Copy TSX to grab the React and Tailwind CSS component, then paste it into your codebase. The four tab labels, icons and micro-status strings live in one content file, so you can rename Canvas, Motion, Tokens and Ship to match your own workspace views.

### Is the Fluid Segmented Tab Switcher template free to use?
The Fluid Segmented Tab Switcher prompt and its DESIGN.md are free for personal and non-commercial use under CC BY-NC 4.0. Commercial or client work needs a VibeFather Pro membership, which also unlocks the full prompt and the source code of the demo so you can study how the spring capsule and rim tracking are wired.

### Can I change the spring stiffness, damping and overshoot of the tab switcher?
Yes. Open the Controls pill in the bottom-right corner and drag the live sliders for spring stiffness, damping and overshoot stretch. The capsule responds immediately, so you can tune how far the highlight stretches with horizontal velocity before settling into its detent. Those settings drive the same spring physics that the exported TSX uses, so what you see is what you ship.

### How do I turn off the mechanical click sounds in the tab switcher?
Open Controls from the bottom-right pill and switch the audio toggle off. The Web Audio clicks are gated behind your first click or keypress, so nothing plays on page load, and the toggle silences them for the rest of the session. If you prefer no sound at all in your own build, remove the sound engine call from the copied TSX.

### Does the Fluid Segmented Tab Switcher respect reduced motion settings?
The Fluid Segmented Tab Switcher includes a reduced-motion fallback that replaces the spring overshoot and liquid stretch with a short crisp glide, and keyboard shortcut hints are hidden on touchscreens. The four studio finishes, the specular rim tracking and the synchronized micro-status pill all keep working in that mode, so the control stays legible without the motion.

### How do I install or reuse the Fluid Segmented Tab Switcher UI component in my project?
Run npx shadcn@latest add https://vibefather.ai/r/fluid-segmented-tab-switcher.json for direct React + Tailwind integration, or copy the prompt (npx vibefather add fluid-segmented-tab-switcher) and replace [BRAND], [CANVAS_STATUS], [MOTION_STATUS] and [TOKENS_STATUS] inside Claude Code, Cursor, or Codex.

### Does Fluid Segmented Tab Switcher work with Vue, Svelte, Ant Design, or non-shadcn apps?
Yes. Alongside React/Tailwind source and shadcn Registry JSON, Fluid Segmented Tab Switcher includes a framework-agnostic prompt and Google Labs DESIGN.md tokens so any AI coding agent can adapt the exact physics, surfaces, and states to your stack.

### Can I use Fluid Segmented Tab Switcher in personal and commercial projects?
Fluid Segmented Tab Switcher's live demo, prompt, DESIGN.md, and shadcn Registry endpoint are free for personal non-commercial projects under CC BY-NC 4.0. Commercial apps and client delivery require VibeFather Pro.

---

[← All assets](../../README.md) · [All UI components](../README.md) · [Fluid Segmented Tab Switcher on VibeFather](https://vibefather.ai/components/fluid-segmented-tab-switcher?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
