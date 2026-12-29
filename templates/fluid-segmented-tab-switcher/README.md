# Fluid Segmented Tab Switcher

> Pure obsidian stage for a velocity-spring liquid-pill tab switcher with optical rim refraction and click SFX.

<a href="https://vibefather.ai/templates/fluid-segmented-tab-switcher?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-cover"><img src="https://media.vibefather.ai/t/fluid-segmented-tab-switcher/af51c4c2-0f69-4956-a070-d1deec87568a/webp.ffa910390e.webp" width="100%" alt="Fluid Segmented Tab Switcher — Liquid Pill Segmented Tab Switcher UI built by Claude Opus 5.6"></a>

**[▶ Live demo on VibeFather](https://vibefather.ai/templates/fluid-segmented-tab-switcher?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-top)** · [prompt.md](prompt.md) · [中文提示词](prompt.zh-CN.md) · [DESIGN.md](DESIGN.md) · [中文设计规范](DESIGN.zh-CN.md)

Fluid Segmented Tab Switcher is a pure-stage atomic UI component studio centered on a single sculptural liquid-pill segmented navigation control resting on a deep pitch obsidian canvas. Crafted for frontend engineers, developer-tool teams, and design-system builders seeking tactile mode switching without pulling in bloated animation suites, the initial viewport strips away every permanent navbar, open preset bar, open code strip, and footer so the generously scaled floating capsule owns the full composition on both desktop and mobile screens. Switching across four invented workspace views—Canvas, Motion, Tokens, and Ship—drives a real-time Hooke's-law spring physics integrator that stretches the sliding mercury-glass highlight capsule in proportion to horizontal velocity, glides smoothly into subtle elastic overshoot, and settles with a crisp physical detent. Along the top bezel of the recessed obsidian track, an optical hairline specular rim tracks both the moving capsule and pointer hover position, creating machined dark-glass depth without noisy neon clutter. Each tab pairs smooth icon-and-label morphing with a compact synchronized micro-status pill nestled right inside the floating unit, updating live mode telemetry and color-keyed status pulses instantaneously alongside soft, pitch-stepped Web Audio mechanical clicks gated strictly behind the first user gesture. A single compact floating translucent pill tucked in the bottom-right corner keeps Controls and Code collapsed by default; opening Controls reveals one unified four-finish switcher, live spring stiffness, damping, and overshoot sliders, and an audio toggle, while opening Code slides out a syntax-highlighted drawer with one-click Copy TSX for the cleanly isolated React and Tailwind component.

| | |
|---|---|
| Category | [SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) |
| Site type | [SaaS](../../types/saas.md), [Dashboard](../../types/dashboard.md) |
| Style | [Dark](../../styles/dark.md), [Minimal](../../styles/minimal.md), [Glass](../../styles/glass.md) |
| Effects | Micro-interactions, Page Transitions, Tactile Sound |
| Stack | Vite 6 + React 19 + TypeScript + Tailwind CSS 4 + lucide-react |
| Pages | 1 |
| Built with | <img src="https://vibefather.ai/icons/tools/claude.svg" width="13" height="13" alt=""> [Claude Opus 5.6](../../models/claude-opus-5-6.md) in Claude Code |
| Access | Free for personal and non-commercial use (CC BY-NC 4.0) |

## Live demos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://vibefather.ai/templates/fluid-segmented-tab-switcher?case=af51c4c2-0f69-4956-a070-d1deec87568a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case"><img src="https://media.vibefather.ai/t/fluid-segmented-tab-switcher/af51c4c2-0f69-4956-a070-d1deec87568a/shot_desktop.fcdadd5e8a.webp" width="100%" alt="Fluid Segmented Tab Switcher — Design engineering IDE, built by Claude Opus 5.6 in Claude Code"></a><br>
<b>Design engineering IDE</b><br>
<sub>Built by <img src="https://vibefather.ai/icons/tools/claude.svg" width="12" height="12" alt="">&nbsp;Claude Opus 5.6 in Claude Code · <a href="https://vibefather.ai/templates/fluid-segmented-tab-switcher?case=af51c4c2-0f69-4956-a070-d1deec87568a&utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-case">Open live demo</a></sub>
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

1. Copy [prompt.md](prompt.md), or run `npx vibefather add fluid-segmented-tab-switcher` in your project.
2. Replace the `[VARIABLES]` with your own brand, copy and details.
3. Paste it into Claude Code, Codex, Cursor or another AI coding agent and let it build. [DESIGN.md](DESIGN.md) holds the colors, type and spacing on their own if you only want the look.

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

### How do I build a fluid segmented tab switcher website template with AI?
Copy the prompt from this page or run npx vibefather add fluid-segmented-tab-switcher, replace [BRAND], [CANVAS_STATUS], [MOTION_STATUS] and [TOKENS_STATUS] with your own content, and paste it into Claude Code, Codex, Cursor or another AI coding agent. The live demo was built from exactly that text.

### Which AI model built the Fluid Segmented Tab Switcher website template demo?
The Design engineering IDE case was built by Claude Opus 5.6 in Claude Code. Each build used the published prompt with nothing added.

### What tech stack and pages does the Fluid Segmented Tab Switcher website template use?
Fluid Segmented Tab Switcher is a single-page website template tailored for product launches and showcasing work, built with React and Tailwind CSS and micro-interactions, page transitions and tactile sound. The prompt fixes the stack so every AI tool builds the same kind of project, and the result runs as a static site you can host anywhere.

### Can I use the Fluid Segmented Tab Switcher website template for a client or a business?
The Fluid Segmented Tab Switcher website template prompt and DESIGN.md are free for personal, non-commercial projects under CC BY-NC 4.0. Client work and commercial use need VibeFather Pro, which also includes the source code of the live demo.

### Does the Fluid Segmented Tab Switcher website template work on mobile?
Yes. Every Fluid Segmented Tab Switcher build was tested on a phone-sized screen as well as desktop before it went live, checking layout, text size and touch targets. Open the live demo on your phone, or switch the preview on this page to mobile view, to check it yourself.

---

[← All templates](../../README.md) · [More SaaS, AI & App Sites](../../README.md#saas-ai--app-sites) · [Fluid Segmented Tab Switcher on VibeFather](https://vibefather.ai/templates/fluid-segmented-tab-switcher?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=template-bottom)
